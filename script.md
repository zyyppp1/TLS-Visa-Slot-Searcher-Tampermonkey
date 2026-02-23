# TLS-Visa-Slot-Searcher-Tampermonkey
// ==UserScript==
// @name         TLS Visa Monitor (法国签证监控) - V3.1 网页快照版
// @namespace    http://tampermonkey.net/
// @version      3.1
// @description  引入HTML网页快照下载，保存最直观的放号现场！支持钟摆巡逻与JSON日志。
// @author       Joey
// @match        *://visas-fr.tlscontact.com/*
// @grant        GM_xmlhttpRequest
// @grant        GM_notification
// @grant        GM_setValue
// @grant        GM_getValue
// @connect      api.telegram.org
// ==/UserScript==

(function() {
    'use strict';

    if (window.top !== window.self) return;

    const KEYWORD = "We currently don’t have any appointment slots available";
    const ANCHOR_KEYWORD = "Select a slot";
    const LOGOUT_KEYWORDS = ["Session expired", "session has expired", "log in again", "Log in", "Log In"];

    let countdownTimer = null;
    let pageCheckDone = false;
    let retryCount = 0;

    // ================== 1. 基础功能与日志模块 ==================

    function appendRuntimeLog(actionType, details = {}) {
        let logs = [];
        try { logs = JSON.parse(GM_getValue('tls_runtime_logs', '[]')); } catch (e) { logs = []; }
        const now = new Date();
        logs.push({ timestamp: now.toISOString(), localTime: now.toLocaleTimeString(), action: actionType, ...details });
        if (logs.length > 500) logs = logs.slice(-500);
        GM_setValue('tls_runtime_logs', JSON.stringify(logs));
        console.log(`[LOG] ${actionType}`, details);
    }

    function openLogViewer() {
        let logs = [];
        try { logs = JSON.parse(GM_getValue('tls_runtime_logs', '[]')); } catch (e) {}
        const win = window.open('', '_blank');
        if (win) {
            win.document.title = "TLS Monitor 运行日志";
            win.document.body.style.fontFamily = "Consolas, Monaco, monospace";
            win.document.body.style.backgroundColor = "#1e1e1e";
            win.document.body.style.color = "#d4d4d4";
            win.document.body.style.padding = "20px";
            win.document.body.style.lineHeight = "1.5";
            const header = `<h2 style="color: #4CAF50;">TLS 签证监控运行日志 (最近 ${logs.length} 条)</h2>`;
            const tips = `<p style="color: #9cdcfe;">提示：按 F5 可刷新此页面获取最新日志。最新记录在最底部。</p><hr style="border-color:#333;"/>`;
            win.document.body.innerHTML = header + tips + `<pre style="white-space: pre-wrap; word-wrap: break-word;">${JSON.stringify(logs, null, 4)}</pre>`;
        } else alert("⚠️ 浏览器拦截了弹出窗口，请允许本网站弹出新窗口！");
    }

    function sendTelegramAlert(token, chatId, message) {
        if (!token || !chatId) return;
        GM_xmlhttpRequest({
            method: "POST",
            url: `https://api.telegram.org/bot${token}/sendMessage`,
            headers: { "Content-Type": "application/json" },
            data: JSON.stringify({ chat_id: chatId, text: message, parse_mode: "Markdown" })
        });
    }

    function playAlertSound(durationSeconds = 3, frequency = 880) {
        try {
            const ctx = new (window.AudioContext || window.webkitAudioContext)();
            const osc = ctx.createOscillator();
            osc.type = 'sine';
            osc.frequency.setValueAtTime(frequency, ctx.currentTime);
            osc.connect(ctx.destination);
            osc.start();
            osc.stop(ctx.currentTime + durationSeconds);
        } catch (e) {}
    }

    // 🌟 升级版：支持纯文本和 HTML 快照下载
    function downloadLog(content, reason, isHtml = false) {
        const mimeType = isHtml ? "text/html;charset=utf-8" : "text/plain;charset=utf-8";
        const extension = isHtml ? "html" : "txt";

        const blob = new Blob([content], { type: mimeType });
        const url = URL.createObjectURL(blob);
        const a = document.createElement("a");
        a.href = url;
        const timestamp = new Date().toISOString().replace(/[:.]/g, '-');
        a.download = `TLS_Log_${reason}_${timestamp}.${extension}`;
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
    }

    // ================== 2. 核心监控逻辑 ==================

    function checkSlots() {
        if (!GM_getValue('is_running', false)) return;

        const pageText = document.body.innerText;

        // 🌟 提前抓取并修补网页的 HTML 代码，备用
        let pageHtml = document.documentElement.outerHTML;
        pageHtml = pageHtml.replace('<head>', '<head><base href="https://visas-fr.tlscontact.com/">');

        const token = GM_getValue('tg_token', '');
        const chatId = GM_getValue('tg_chatid', '');
        const minSec = parseInt(GM_getValue('min_sec', 240));
        const maxSec = parseInt(GM_getValue('max_sec', 300));

        appendRuntimeLog("CHECK_PAGE_CONTENT", { retryCount: retryCount });

        if (LOGOUT_KEYWORDS.some(kw => pageText.includes(kw))) {
            appendRuntimeLog("SESSION_LOGOUT_DETECTED", { action: "PAUSE_SCRIPT" });
            sendTelegramAlert(token, chatId, "⚠️ **签证监控报警**\n检测到账号可能已退出登录 (Session expired)，请回到电脑前人工重新登录！");
            downloadLog(pageText, "登出报错现场"); // 报错现场依然保留 txt 格式，比较小
            GM_setValue('is_running', false); updateStatusUI();
            let statusEl = document.getElementById('tls-status-text');
            if (statusEl) { statusEl.style.color = "#FF0000"; statusEl.innerText = `❌ Session已过期！`; }
            return;
        }

        if (GM_getValue('needs_first_test', false)) {
            appendRuntimeLog("FIRST_RUN_TEST", { action: "SEND_TEST_NOTIFICATION" });
            playAlertSound(0.5, 440);
            sendTelegramAlert(token, chatId, "✅ **TLS 监控已启动 (V3.1 网页快照版)！**\n系统将自动在您选定的几个月份中来回模拟点击检查...");
            downloadLog(pageHtml, "启动测试日志", true); // 🌟 测试时下载 HTML
            GM_setValue('needs_first_test', false);
        }

        if (pageText.includes(KEYWORD)) {
            retryCount = 0;
            const waitTime = Math.floor(Math.random() * (maxSec - minSec + 1)) + minSec;
            appendRuntimeLog("NO_SLOTS_FOUND", { action: "WAITING_FOR_NEXT_MOVE", waitSeconds: waitTime });
            startCountdown(waitTime);

        } else if (pageText.includes(ANCHOR_KEYWORD)) {
            appendRuntimeLog("SLOTS_FOUND_ALERT", { action: "STOP_AND_NOTIFY" });
            retryCount = 0;
            playAlertSound(3, 880);

            // 抓取当前页面显示的月份名称发给你
            const activeMonthEl = document.querySelector('.MonthSelector_--selected__5re9q');
            const foundMonth = activeMonthEl ? activeMonthEl.innerText : "未知月份";

            sendTelegramAlert(token, chatId, `🎉 **法国签证可能有号了！**\n\n📅 疑似有号月份: **${foundMonth}**\n无号提示已消失，且页面加载正常！\n🔗 [点我立刻去浏览器](${window.location.href})`);
            GM_notification({ title: "🚨 签证有号了！", text: "TLS 页面发生变动，快去抢号！", timeout: 10000 });

            downloadLog(pageHtml, "发现名额现场", true); // 🌟 放号时下载 HTML

            GM_setValue('is_running', false); updateStatusUI();
            let statusEl = document.getElementById('tls-status-text');
            if (statusEl) { statusEl.style.color = "#FF0000"; statusEl.innerText = `🚨 可能放号了！已暂停！`; }
        } else {
            retryCount++;
            let statusEl = document.getElementById('tls-status-text');
            if (retryCount <= 5) {
                appendRuntimeLog("DOM_NOT_READY", { action: "WAIT_AND_RETRY", retryCount: retryCount });
                if(statusEl) { statusEl.style.color = "#ffa500"; statusEl.innerText = `⏳ 等待页面渲染 (${retryCount}/5)...`; }
                setTimeout(checkSlots, 3000);
            } else {
                appendRuntimeLog("DOM_TIMEOUT", { action: "FORCE_RELOAD" });
                retryCount = 0;
                if(statusEl) { statusEl.style.color = "#FFD700"; statusEl.innerText = `🔄 页面卡死，强制刷新中...`; }
                location.reload();
            }
        }
    }

    // ================== 3. 核心：钟摆巡逻算法 ==================

    function patrolToNextMonth() {
        const maxDepth = parseInt(GM_getValue('tls_max_depth', 0));
        let currentDepth = parseInt(GM_getValue('tls_current_depth', 0));
        let direction = parseInt(GM_getValue('tls_direction', 1)); // 1为往右(下个月)，-1为往左(上个月)

        const btnNext = document.querySelector('a[data-testid="btn-next-month-available"]');
        const btnPrev = document.querySelector('a[data-testid="btn-prev-month-available"]');
        const activeMonthEl = document.querySelector('.MonthSelector_--selected__5re9q');
        const currentMonthName = activeMonthEl ? activeMonthEl.innerText : "未知";

        let statusEl = document.getElementById('tls-status-text');

        // 如果用户选择了“只刷当前月”，或者页面上根本没有前后按钮，直接执行普通的物理刷新
        if (maxDepth === 0 || (!btnNext && !btnPrev)) {
            appendRuntimeLog("EXECUTE_RELOAD", { reason: "Max depth 0 or no buttons" });
            if(statusEl) statusEl.innerText = `🔄 正在刷新本月...`;
            location.reload();
            return;
        }

        let clicked = false;
        let actionLog = "";

        if (direction === 1) { // 尝试往右走
            if (currentDepth < maxDepth && btnNext) {
                btnNext.click();
                currentDepth++;
                clicked = true;
                actionLog = "向后翻页 (-> 下个月)";
            } else {
                // 碰壁了，掉头往回走
                direction = -1;
                if (btnPrev) {
                    btnPrev.click();
                    currentDepth--;
                    clicked = true;
                    actionLog = "触顶掉头，向前翻页 (<- 上个月)";
                }
            }
        } else { // 尝试往左走
            if (currentDepth > 0 && btnPrev) {
                btnPrev.click();
                currentDepth--;
                clicked = true;
                actionLog = "向前翻页 (<- 上个月)";
            } else {
                // 退回到原点了，掉头重新往后走
                direction = 1;
                if (btnNext) {
                    btnNext.click();
                    currentDepth++;
                    clicked = true;
                    actionLog = "触底掉头，向后翻页 (-> 下个月)";
                }
            }
        }

        if (clicked) {
            GM_setValue('tls_current_depth', currentDepth);
            GM_setValue('tls_direction', direction);
            appendRuntimeLog("SPA_PATROL_CLICK", {
                action: actionLog,
                fromMonth: currentMonthName,
                newDepth: currentDepth,
                direction: direction === 1 ? "Forward" : "Backward"
            });
            if(statusEl) {
                statusEl.style.color = "#FFD700";
                statusEl.innerText = `🔄 ${actionLog}...`;
            }
            // 给 React 5秒钟拉取并渲染新月份数据
            setTimeout(checkSlots, 5000);
        } else {
            // 防卡死兜底：如果逻辑出错没点到任何东西，强制刷新
            appendRuntimeLog("EXECUTE_RELOAD", { reason: "Patrol logic stuck, fallback to reload" });
            location.reload();
        }
    }

    function startCountdown(seconds) {
        clearInterval(countdownTimer);
        let statusEl = document.getElementById('tls-status-text');
        let remain = seconds;

        countdownTimer = setInterval(() => {
            if (!GM_getValue('is_running', false)) {
                clearInterval(countdownTimer);
                if(statusEl) {
                    statusEl.innerText = "状态: 🔴 已暂停";
                    statusEl.style.color = "#f44336";
                }
                return;
            }
            if (remain <= 0) {
                clearInterval(countdownTimer);
                patrolToNextMonth(); // 🌟 倒计时结束，执行钟摆巡逻
            } else {
                if(statusEl) {
                    statusEl.style.color = "#4CAF50";
                    statusEl.innerText = `🟢 监控中 | 暂无名额 | ${remain}s 后动作`;
                }
                remain--;
            }
        }, 1000);
    }

    function updateStatusUI() {
        const statusEl = document.getElementById('tls-status-text');
        const btnStart = document.getElementById('tls-btn-start');
        const btnStop = document.getElementById('tls-btn-stop');
        if (!statusEl) return;

        const isRunning = GM_getValue('is_running', false);
        if (isRunning) {
            statusEl.innerText = "状态: 🟢 正在等待执行...";
            statusEl.style.color = "#4CAF50";
            btnStart.style.opacity = "0.5";
            btnStop.style.opacity = "1";
        } else {
            statusEl.innerText = "状态: 🔴 已暂停";
            statusEl.style.color = "#f44336";
            btnStart.style.opacity = "1";
            btnStop.style.opacity = "0.5";
        }
    }

    function createUI() {
        if (document.getElementById('tls-monitor-panel')) return;

        const panel = document.createElement('div');
        panel.id = 'tls-monitor-panel';
        panel.style = "position:fixed; bottom:20px; left:20px; z-index:999999; background:white; border:2px solid #0a308f; border-radius:8px; padding:15px; width:280px; box-shadow: 0 4px 15px rgba(0,0,0,0.2); font-family:sans-serif; color:#333;";

        panel.innerHTML = `
            <h3 style="margin:0 0 12px 0; font-size:16px; color:#0a308f; text-align:center;">🇫🇷 TLS 签证监控台</h3>

            <div style="margin-bottom:8px;">
                <label style="font-size:12px; font-weight:bold;">Telegram Token:</label>
                <input id="tls-token" type="text" style="width:100%; box-sizing:border-box; padding:4px; border:1px solid #ccc; border-radius:4px;" value="${GM_getValue('tg_token', '8588347453:AAEJDb48aRzy10xEe4yL_CKgWWj3mrowDhI')}">
            </div>

            <div style="margin-bottom:8px;">
                <label style="font-size:12px; font-weight:bold;">Chat ID:</label>
                <input id="tls-chatid" type="text" style="width:100%; box-sizing:border-box; padding:4px; border:1px solid #ccc; border-radius:4px;" value="${GM_getValue('tg_chatid', '6875216035')}">
            </div>

            <div style="margin-bottom:8px;">
                <label style="font-size:12px; font-weight:bold;">监控范围 (自动左右翻页):</label>
                <select id="tls-depth" style="width:100%; padding:4px; border:1px solid #ccc; border-radius:4px;">
                    <option value="0" ${GM_getValue('tls_max_depth', 0) == 0 ? 'selected' : ''}>只刷当前月 (不翻页)</option>
                    <option value="1" ${GM_getValue('tls_max_depth', 0) == 1 ? 'selected' : ''}>当前月 + 往后 1 个月</option>
                    <option value="2" ${GM_getValue('tls_max_depth', 0) == 2 ? 'selected' : ''}>当前月 + 往后 2 个月</option>
                    <option value="3" ${GM_getValue('tls_max_depth', 0) == 3 ? 'selected' : ''}>当前月 + 往后 3 个月</option>
                </select>
            </div>

            <div style="margin-bottom:12px; display:flex; justify-content:space-between;">
                <div style="width:48%">
                    <label style="font-size:12px; font-weight:bold;">最短等待(秒):</label>
                    <input id="tls-min" type="number" style="width:100%; box-sizing:border-box; padding:4px; border:1px solid #ccc; border-radius:4px;" value="${GM_getValue('min_sec', 240)}">
                </div>
                <div style="width:48%">
                    <label style="font-size:12px; font-weight:bold;">最长等待(秒):</label>
                    <input id="tls-max" type="number" style="width:100%; box-sizing:border-box; padding:4px; border:1px solid #ccc; border-radius:4px;" value="${GM_getValue('max_sec', 300)}">
                </div>
            </div>

            <div style="display:flex; gap:10px; margin-bottom:10px;">
                <button id="tls-btn-start" style="flex:1; background:#4CAF50; color:white; border:none; padding:8px; border-radius:4px; cursor:pointer; font-weight:bold;">▶️ 开始</button>
                <button id="tls-btn-stop" style="flex:1; background:#f44336; color:white; border:none; padding:8px; border-radius:4px; cursor:pointer; font-weight:bold;">⏸️ 暂停</button>
            </div>

            <div style="display:flex; margin-bottom:10px;">
                <button id="tls-btn-log" style="width:100%; background:#2196F3; color:white; border:none; padding:6px; border-radius:4px; cursor:pointer; font-weight:bold; font-size:12px;">📜 查看 JSON 运行日志</button>
            </div>

            <div id="tls-status-text" style="font-size:13px; font-weight:bold; text-align:center;">状态: 加载中...</div>
        `;
        document.body.appendChild(panel);

        document.getElementById('tls-btn-start').onclick = () => {
            GM_setValue('tg_token', document.getElementById('tls-token').value.trim());
            GM_setValue('tg_chatid', document.getElementById('tls-chatid').value.trim());
            GM_setValue('min_sec', parseInt(document.getElementById('tls-min').value));
            GM_setValue('max_sec', parseInt(document.getElementById('tls-max').value));
            GM_setValue('tls_max_depth', parseInt(document.getElementById('tls-depth').value));

            // 🌟 每次点击开始，重置巡逻状态，以当前页面为原点（深度0）
            GM_setValue('tls_current_depth', 0);
            GM_setValue('tls_direction', 1); // 1表示准备向右(未来)翻页

            GM_setValue('is_running', true);
            GM_setValue('needs_first_test', true);
            updateStatusUI();

            clearInterval(countdownTimer);
            checkSlots();
        };

        document.getElementById('tls-btn-stop').onclick = () => {
            GM_setValue('is_running', false);
            appendRuntimeLog("USER_STOPPED_SCRIPT");
            updateStatusUI();
            clearInterval(countdownTimer);
        };

        document.getElementById('tls-btn-log').onclick = () => openLogViewer();
        updateStatusUI();
    }

    // ================== 4. SPA 路由侦测 与 异常跳转防踢 ==================
    setInterval(() => {
        const currentUrl = window.location.href;
        const isRunning = GM_getValue('is_running', false);
        const pageText = document.body.innerText || "";

        const isLoggedOut = LOGOUT_KEYWORDS.some(kw => pageText.includes(kw));

        if (currentUrl.includes("appointment-booking")) {
            createUI();
            if (isRunning && !pageCheckDone) {
                pageCheckDone = true;
                retryCount = 0;
                setTimeout(checkSlots, 5000);
            }
        }

        if (isRunning && (!currentUrl.includes("appointment-booking") || isLoggedOut)) {
            console.error("❌ 触发异常跳转拦截：网址变更，监控被迫中止！");

            const token = GM_getValue('tg_token', '');
            const chatId = GM_getValue('tg_chatid', '');

            appendRuntimeLog("UNEXPECTED_REDIRECT_DETECTED", { current_page: currentUrl });
            sendTelegramAlert(token, chatId, `⚠️ **签证监控报警**\n检测到页面被强制跳转，Session大概率已被强制踢出！\n\n当前已被重定向至:\n${currentUrl}\n\n请回到电脑前人工重新登录！`);

            playAlertSound(2, 440);
            GM_setValue('is_running', false);
            GM_notification({ title: "🚨 监控掉线", text: "页面发生强制跳转，已暂停监控！", timeout: 10000 });

            pageCheckDone = false;
            retryCount = 0;
            let statusEl = document.getElementById('tls-status-text');
            if (statusEl) { statusEl.style.color = "#FF0000"; statusEl.innerText = `❌ Session已过期/被踢出！`; }
        } else if (!currentUrl.includes("appointment-booking")) {
            pageCheckDone = false;
            retryCount = 0;
            let panel = document.getElementById('tls-monitor-panel');
            if (panel) panel.remove();
        }
    }, 1000);

})();