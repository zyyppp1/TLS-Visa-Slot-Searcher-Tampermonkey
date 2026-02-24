// ==UserScript==
// @name         TLS Visa Monitor (法国签证监控) - V4.2 智能起步版
// @namespace    http://tampermonkey.net/
// @version      4.2
// @description  全链路 RPA：支持识别已登录状态(自动点头像->My application)，掉线自动回城，高价号自定义抢占！
// @author       Joey
// @match        *://*.tlscontact.com/*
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
    const EXPIRE_KEYWORDS = ["Session expired", "session has expired", "log in again"];
    
    let countdownTimer = null;
    let pageCheckDone = false; 
    let retryCount = 0;
    let lastUrl = ""; 

    // ================== 1. 基础功能、日志与 JSON 拦截模块 ==================

    function extractSlotsData(html) {
        try {
            let searchStr = '"availableAppointments":[';
            let idx = html.indexOf(searchStr);
            if (idx === -1) { searchStr = '\\"availableAppointments\\":['; idx = html.indexOf(searchStr); }
            if (idx !== -1) {
                let startIdx = html.indexOf('[', idx);
                let count = 0, isStr = false;
                for (let i = startIdx; i < html.length; i++) {
                    if (html[i] === '"' && html[i-1] !== '\\') isStr = !isStr;
                    if (!isStr) {
                        if (html[i] === '[') count++;
                        if (html[i] === ']') count--;
                    }
                    if (count === 0) {
                        let arrStr = html.substring(startIdx, i + 1);
                        if (arrStr.includes('\\"')) arrStr = arrStr.replace(/\\"/g, '"');
                        return JSON.parse(arrStr);
                    }
                }
            }
        } catch (e) { console.error("TLS JSON Interceptor Failed:", e); }
        return null;
    }

    function appendRuntimeLog(actionType, details = {}) {
        let logs = [];
        try { logs = JSON.parse(GM_getValue('tls_runtime_logs', '[]')); } catch (e) { logs = []; }
        const now = new Date();
        logs.push({ timestamp: now.toISOString(), localTime: now.toLocaleTimeString(), action: actionType, ...details });
        if (logs.length > 500) logs = logs.slice(-500);
        GM_setValue('tls_runtime_logs', JSON.stringify(logs));
        console.log(`[LOG] ${actionType}`, details);
    }

    function saveSnapshot(htmlContent, monthName, slotsData) {
        let snapshots = [];
        try { snapshots = JSON.parse(GM_getValue('tls_snapshots', '[]')); } catch (e) { snapshots = []; }
        let fixedHtml = htmlContent.replace('<head>', '<head><base href="https://visas-fr.tlscontact.com/">');
        snapshots.push({ time: new Date().toLocaleString(), month: monthName, html: fixedHtml, jsonData: slotsData });
        if (snapshots.length > 10) snapshots = snapshots.slice(-10);
        GM_setValue('tls_snapshots', JSON.stringify(snapshots));
    }

    function openSnapshotViewer() {
        let snapshots = [];
        try { snapshots = JSON.parse(GM_getValue('tls_snapshots', '[]')); } catch (e) {}
        if (snapshots.length === 0) { alert("暂无放号快照记录！"); return; }
        const win = window.open('', '_blank');
        if (win) {
            win.document.title = "TLS Monitor 案发现场快照";
            let listHtml = `<h2 style="color: #d32f2f; font-family: sans-serif; padding: 20px;">📸 TLS 发现名额历史快照 (含 JSON 数据)</h2>`;
            listHtml += `<p style="padding-left: 20px; color: #666;">点击下方时间链接，即可在当前页面 1:1 还原案发现场：</p><ul style="line-height: 2; font-family: sans-serif;">`;
            snapshots.forEach((s, idx) => {
                win[`snapshot_html_${idx}`] = s.html;
                listHtml += `<li>
                    <a href="#" style="color: #1976d2; font-weight: bold; text-decoration: none; font-size: 16px;" onclick="document.open(); document.write(window['snapshot_html_${idx}']); document.close(); return false;">${s.time} - 疑似有号月份: ${s.month}</a>
                    <div style="background: #1e1e1e; color: #4CAF50; padding: 10px; margin: 5px 0 15px 0; border-radius: 6px; font-family: monospace; max-height: 150px; overflow-y: auto;">
                        ${s.jsonData ? JSON.stringify(s.jsonData, null, 2) : "无拦截到有效的 JSON 数据"}
                    </div>
                </li>`;
            });
            listHtml += `</ul>`;
            win.document.body.innerHTML = listHtml;
            win.document.body.style.backgroundColor = "#f5f5f5";
        }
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
        }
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

    // ================== 2. 自动化辅助与抢号核心算法 ==================

    function autoClickNode(regexText) {
        const tags = ['button', 'a', 'span', 'p', 'div'];
        for (const tag of tags) {
            const els = Array.from(document.querySelectorAll(tag));
            for (const el of els) {
                if (el.innerText && regexText.test(el.innerText.trim()) && el.offsetParent !== null && !el.disabled) {
                    const hasMatchingChild = Array.from(el.children).some(c => c.innerText && regexText.test(c.innerText.trim()));
                    if (!hasMatchingChild) {
                        console.log(`[RPA] 自动点击了元素: "${el.innerText.trim()}"`);
                        el.click();
                        return true;
                    }
                }
            }
        }
        return false;
    }

    async function attemptAutoBooking() {
        console.log("🤖 启动自动抢号算法...");
        const getFee = () => {
            const elements = Array.from(document.querySelectorAll('p, div, span'));
            const feeNode = elements.find(el => el.innerText && el.innerText.includes('TLScontact fees') && el.children.length <= 3);
            if (feeNode) {
                const match = feeNode.innerText.match(/([\d.]+)/);
                return match ? parseFloat(match[1]) : null;
            }
            return null;
        };

        const baseFee = getFee();
        if (baseFee === null) return { success: false };

        const allNodes = Array.from(document.querySelectorAll('*'));
        const timeNodes = allNodes.filter(el => {
            if (el.children.length > 0) return false; 
            return /^\d{2}:\d{2}$/.test((el.innerText || "").trim());
        });

        const clickableSlots = timeNodes.map(node => node.closest('button') || node.closest('div[role="button"]') || node.closest('a') || node)
            .filter(el => !((el.innerText || "").includes('unavailable')) && !el.disabled && !el.className.includes('disabled'));

        const uniqueSlots = [...new Set(clickableSlots)];
        const acceptPrime = GM_getValue('tls_enable_autoprime', false);

        for (let slot of uniqueSlots) {
            const timeText = slot.innerText.trim();
            slot.click();
            await new Promise(r => setTimeout(r, 800));
            
            const currentFee = getFee();
            
            if (currentFee !== null && (currentFee <= baseFee || acceptPrime)) {
                let slotType = (currentFee <= baseFee) ? "Standard(免费)" : "Prime/Premium(高价)";
                console.log(`✅ 确认锁定号源: ${slotType}！准备秒抢...`);
                
                const bookBtn = Array.from(document.querySelectorAll('button')).find(b => b.innerText && b.innerText.includes('Book your appointment') && !b.disabled);
                if (bookBtn) {
                    appendRuntimeLog("AUTO_BOOKING_SUCCESS", { timeLocked: timeText, baseFee: baseFee, confirmedFee: currentFee, slotType: slotType });
                    GM_setValue('is_running', false); updateStatusUI();
                    bookBtn.click();
                    return { success: true, time: timeText, type: slotType, fee: currentFee };
                }
            }
        }
        return { success: false };
    }

    // ================== 3. 核心监控逻辑 (仅在最后一步运行) ==================

    async function checkSlots() {
        if (!GM_getValue('is_running', false)) return;

        const pageText = document.body.innerText;
        const pageHtml = document.documentElement.outerHTML; 
        const token = GM_getValue('tg_token', '');
        const chatId = GM_getValue('tg_chatid', '');
        const minSec = parseInt(GM_getValue('min_sec', 130)); 
        const maxSec = parseInt(GM_getValue('max_sec', 180)); 

        appendRuntimeLog("CHECK_PAGE_CONTENT", { retryCount: retryCount });

        if (GM_getValue('needs_first_test', false)) {
            appendRuntimeLog("FIRST_RUN_TEST", { action: "SEND_TEST_NOTIFICATION" });
            playAlertSound(0.5, 440); 
            sendTelegramAlert(token, chatId, "✅ **TLS RPA 引擎已抵达战场！**\n系统已进入日历监控阶段。掉线将自动回城，发现号源将按您的策略锁定！"); 
            GM_setValue('needs_first_test', false); 
        }

        let slotsData = extractSlotsData(pageHtml);
        let hasSlotsData = slotsData && Array.isArray(slotsData) && slotsData.length > 0;
        
        if (hasSlotsData || (pageText.includes(ANCHOR_KEYWORD) && !pageText.includes(KEYWORD))) {
            retryCount = 0; 
            playAlertSound(3, 880); 
            
            const activeMonthEl = document.querySelector('.MonthSelector_--selected__5re9q');
            const foundMonth = activeMonthEl ? activeMonthEl.innerText : "未知月份";
            
            saveSnapshot(pageHtml, foundMonth, slotsData);

            let isAutoBookEnabled = GM_getValue('tls_enable_autobook', true);
            let tgMsg = `🎉 **法国签证有号了！**\n\n📅 发现月份: **${foundMonth}**\n`;

            if (isAutoBookEnabled) {
                let bookResult = await attemptAutoBooking();
                if (bookResult.success) {
                    tgMsg += `\n🤖 **自动抢号捷报:**\n成功锁定 **${bookResult.time}** [${bookResult.type}]！\n💳 当前订单费用为: **${bookResult.fee} GBP**\n已自动跳转，请立刻前往电脑支付！\n`;
                    sendTelegramAlert(token, chatId, tgMsg);
                    GM_notification({ title: "🚨 抢号成功！", text: `锁定 ${bookResult.time}，快去支付！`, timeout: 15000 });
                    return; 
                } else {
                    tgMsg += `\n⚠️ **自动抢号提示:**\n自动扫表完毕，当前全为 Prime 高价号，因您未开启接受高价选项，未执行自动跳转。\n`;
                }
            }
            
            if (hasSlotsData) { tgMsg += `\n📦 **底层数据:**\n\`\`\`json\n${JSON.stringify(slotsData, null, 2).substring(0, 3000)}\n\`\`\`\n`; }
            tgMsg += `\n系统正继续保持横跳巡逻！\n🔗 [点我立刻去浏览器](${window.location.href})`;
            sendTelegramAlert(token, chatId, tgMsg);
            
            const waitTime = Math.floor(Math.random() * (maxSec - minSec + 1)) + minSec;
            startCountdown(waitTime);
            
        } else if (pageText.includes(KEYWORD) || (slotsData && slotsData.length === 0)) {
            retryCount = 0; 
            const waitTime = Math.floor(Math.random() * (maxSec - minSec + 1)) + minSec;
            appendRuntimeLog("NO_SLOTS_FOUND", { action: "WAITING_FOR_NEXT_MOVE", waitSeconds: waitTime });
            startCountdown(waitTime);
        } else {
            retryCount++;
            let statusEl = document.getElementById('tls-status-text');
            if (retryCount <= 5) {
                if(statusEl) { statusEl.style.color = "#ffa500"; statusEl.innerText = `⏳ 等待日历渲染 (${retryCount}/5)...`; }
                setTimeout(checkSlots, 3000); 
            } else {
                retryCount = 0;
                if(statusEl) { statusEl.style.color = "#FFD700"; statusEl.innerText = `🔄 页面卡死，强制刷新...`; }
                location.reload();
            }
        }
    }

    function patrolToNextMonth() {
        const maxDepth = parseInt(GM_getValue('tls_max_depth', 1));
        let currentDepth = parseInt(GM_getValue('tls_current_depth', 0));
        let direction = parseInt(GM_getValue('tls_direction', 1));
        const btnNext = document.querySelector('a[data-testid="btn-next-month-available"]');
        const btnPrev = document.querySelector('a[data-testid="btn-prev-month-available"]');

        if (maxDepth === 0 || (!btnNext && !btnPrev)) {
            location.reload(); return;
        }

        let clicked = false;
        if (direction === 1) { 
            if (currentDepth < maxDepth && btnNext) { btnNext.click(); currentDepth++; clicked = true; } 
            else { direction = -1; if (btnPrev) { btnPrev.click(); currentDepth--; clicked = true; } }
        } else { 
            if (currentDepth > 0 && btnPrev) { btnPrev.click(); currentDepth--; clicked = true; } 
            else { direction = 1; if (btnNext) { btnNext.click(); currentDepth++; clicked = true; } }
        }

        if (clicked) {
            GM_setValue('tls_current_depth', currentDepth);
            GM_setValue('tls_direction', direction);
            setTimeout(checkSlots, 5000);
        } else { location.reload(); }
    }

    function startCountdown(seconds) {
        clearInterval(countdownTimer);
        let statusEl = document.getElementById('tls-status-text');
        let remain = seconds;
        
        countdownTimer = setInterval(() => {
            if (!GM_getValue('is_running', false)) { clearInterval(countdownTimer); updateStatusUI(); return; }
            if (remain <= 0) { clearInterval(countdownTimer); patrolToNextMonth(); } 
            else {
                if(statusEl) { statusEl.style.color = "#4CAF50"; statusEl.innerText = `🟢 监控中 | 倒计时 ${remain}s 后翻页`; }
                remain--;
            }
        }, 1000);
    }

    // ================== 4. 全局 UI 模块 ==================

    function updateStatusUI() {
        const statusEl = document.getElementById('tls-status-text');
        const btnStart = document.getElementById('tls-btn-start');
        const btnStop = document.getElementById('tls-btn-stop');
        if (!statusEl) return;
        
        const isRunning = GM_getValue('is_running', false);
        if (isRunning) {
            statusEl.style.color = "#4CAF50";
            btnStart.style.opacity = "0.5";
            btnStop.style.opacity = "1";
        } else {
            statusEl.innerText = "状态: 🔴 已暂停 / 待启动";
            statusEl.style.color = "#f44336";
            btnStart.style.opacity = "1";
            btnStop.style.opacity = "0.5";
        }
    }

    function createUI() {
        if (document.getElementById('tls-monitor-panel')) return;

        const panel = document.createElement('div');
        panel.id = 'tls-monitor-panel';
        panel.style = "position:fixed; bottom:20px; left:20px; z-index:9999999; background:white; border:2px solid #0a308f; border-radius:8px; padding:15px; width:280px; box-shadow: 0 4px 15px rgba(0,0,0,0.2); font-family:sans-serif; color:#333;";
        
        panel.innerHTML = `
            <h3 style="margin:0 0 12px 0; font-size:16px; color:#0a308f; text-align:center;">🇫🇷 TLS RPA 全自动引擎</h3>
            
            <div style="margin-bottom:8px;">
                <label style="font-size:12px; font-weight:bold;">Telegram Token:</label>
                <input id="tls-token" type="text" style="width:100%; box-sizing:border-box; padding:4px; border:1px solid #ccc; border-radius:4px;" value="${GM_getValue('tg_token', '8588347453:AAEJDb48aRzy10xEe4yL_CKgWWj3mrowDhI')}">
            </div>
            
            <div style="margin-bottom:8px;">
                <label style="font-size:12px; font-weight:bold;">Chat ID:</label>
                <input id="tls-chatid" type="text" style="width:100%; box-sizing:border-box; padding:4px; border:1px solid #ccc; border-radius:4px;" value="${GM_getValue('tg_chatid', '6875216035')}">
            </div>
            
            <div style="margin-bottom:8px;">
                <label style="font-size:12px; font-weight:bold;">监控范围 (抵达日历后):</label>
                <select id="tls-depth" style="width:100%; padding:4px; border:1px solid #ccc; border-radius:4px;">
                    <option value="0" ${GM_getValue('tls_max_depth', 1) == 0 ? 'selected' : ''}>只刷当前月 (不翻页)</option>
                    <option value="1" ${GM_getValue('tls_max_depth', 1) == 1 ? 'selected' : ''}>当前月 + 往后 1 个月</option>
                    <option value="2" ${GM_getValue('tls_max_depth', 1) == 2 ? 'selected' : ''}>当前月 + 往后 2 个月</option>
                    <option value="3" ${GM_getValue('tls_max_depth', 1) == 3 ? 'selected' : ''}>当前月 + 往后 3 个月</option>
                </select>
            </div>

            <div style="margin-bottom:8px; display:flex; justify-content:space-between;">
                <div style="width:48%">
                    <label style="font-size:12px; font-weight:bold;">最短等待(秒):</label>
                    <input id="tls-min" type="number" style="width:100%; box-sizing:border-box; padding:4px; border:1px solid #ccc; border-radius:4px;" value="${GM_getValue('min_sec', 130)}">
                </div>
                <div style="width:48%">
                    <label style="font-size:12px; font-weight:bold;">最长等待(秒):</label>
                    <input id="tls-max" type="number" style="width:100%; box-sizing:border-box; padding:4px; border:1px solid #ccc; border-radius:4px;" value="${GM_getValue('max_sec', 180)}">
                </div>
            </div>

            <div style="margin-bottom:6px; display:flex; align-items:center; gap: 5px;">
                <input type="checkbox" id="tls-autobook" ${GM_getValue('tls_enable_autobook', true) ? 'checked' : ''}>
                <label for="tls-autobook" style="font-size:13px; font-weight:bold; color:#4CAF50; cursor:pointer;">⚡ 发现免费标准号自动跳转</label>
            </div>
            
            <div style="margin-bottom:12px; display:flex; align-items:center; gap: 5px;">
                <input type="checkbox" id="tls-autoprime" ${GM_getValue('tls_enable_autoprime', false) ? 'checked' : ''}>
                <label for="tls-autoprime" style="font-size:13px; font-weight:bold; color:#FF9800; cursor:pointer;">💎 接受 Prime 高价号自动跳转</label>
            </div>
            
            <div style="display:flex; gap:10px; margin-bottom:10px;">
                <button id="tls-btn-start" style="flex:1; background:#4CAF50; color:white; border:none; padding:8px; border-radius:4px; cursor:pointer; font-weight:bold;">▶️ 开始</button>
                <button id="tls-btn-stop" style="flex:1; background:#f44336; color:white; border:none; padding:8px; border-radius:4px; cursor:pointer; font-weight:bold;">⏸️ 暂停</button>
            </div>
            
            <div style="display:flex; gap:10px; margin-bottom:10px;">
                <button id="tls-btn-log" style="flex:1; background:#2196F3; color:white; border:none; padding:6px; border-radius:4px; cursor:pointer; font-weight:bold; font-size:12px;">📜 运行日志</button>
                <button id="tls-btn-snapshot" style="flex:1; background:#FF9800; color:white; border:none; padding:6px; border-radius:4px; cursor:pointer; font-weight:bold; font-size:12px;">📸 查看快照</button>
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
            GM_setValue('tls_enable_autobook', document.getElementById('tls-autobook').checked); 
            GM_setValue('tls_enable_autoprime', document.getElementById('tls-autoprime').checked); 
            
            GM_setValue('tls_current_depth', 0);
            GM_setValue('tls_direction', 1); 
            GM_setValue('is_running', true);
            GM_setValue('needs_first_test', true); 
            
            updateStatusUI();
            clearInterval(countdownTimer);
            
            window.__tls_click_attempted = false;
            window.__tls_menu_opened = false; // 重置菜单展开标志
        };

        document.getElementById('tls-btn-stop').onclick = () => {
            GM_setValue('is_running', false);
            appendRuntimeLog("USER_STOPPED_SCRIPT");
            updateStatusUI();
            clearInterval(countdownTimer);
        };

        document.getElementById('tls-btn-log').onclick = () => openLogViewer();
        document.getElementById('tls-btn-snapshot').onclick = () => openSnapshotViewer();
        updateStatusUI();
    }

    // ================== 5. 🌟 终极核心：RPA 路由引擎 (支持自动回城与已登录识别) ==================

    setInterval(() => {
        const currentUrl = window.location.href;
        
        // 跨页面时，重置所有点击和菜单标识
        if (currentUrl !== lastUrl) {
            window.__tls_click_attempted = false;
            window.__tls_menu_opened = false;
            lastUrl = currentUrl;
        }

        createUI(); 

        const isRunning = GM_getValue('is_running', false);
        if (!isRunning) return;

        const pageText = document.body.innerText || "";
        const statusEl = document.getElementById('tls-status-text');

        // 🌟 异常掉线拦截器
        const isBaseUrl = currentUrl.endsWith("/vac/gbLON2fr") || currentUrl.endsWith("/vac/gbLON2fr/");
        const isExpiredText = EXPIRE_KEYWORDS.some(kw => pageText.includes(kw));

        if (!currentUrl.includes("i2-auth") && !isBaseUrl && isExpiredText) {
            if (window.__tls_logout_handled) return; 
            window.__tls_logout_handled = true;

            console.error("❌ 检测到掉线，准备自动回城...");
            const token = GM_getValue('tg_token', '');
            const chatId = GM_getValue('tg_chatid', '');
            
            appendRuntimeLog("SESSION_LOGOUT_REDIRECT", { current_page: currentUrl });
            sendTelegramAlert(token, chatId, `⚠️ **监控掉线报警**\n当前 Session 已失效！\n\n🛫 系统正带您**自动飞回起点**，请您在收到此消息后，直接人工点一下验证码即可恢复监控！`);
            playAlertSound(2, 440);
            
            window.location.href = "https://visas-fr.tlscontact.com/en-us/country/gb/vac/gbLON2fr";
            return;
        }

        // --- 路由状态机逻辑 ---

        if (currentUrl.includes("i2-auth.visas-fr.tlscontact.com")) {
            // 阶段 2: Auth 认证页
            if(statusEl) statusEl.innerText = "🟡 流程 2: 请您手动完成验证码与登录...";
        } 
        else if (currentUrl.includes("/travel-groups")) {
            // 阶段 3: 选组页面
            if(statusEl) statusEl.innerText = "🔄 流程 3: 正在自动点击 Select...";
            if (!window.__tls_click_attempted) {
                window.__tls_click_attempted = autoClickNode(/^Select$|^SELECT$/i);
            }
        }
        else if (currentUrl.includes("/workflow/service-level")) {
            // 阶段 4: 服务等级页面
            if(statusEl) statusEl.innerText = "🔄 流程 4: 正在自动跳过 Service Level...";
            if (!window.__tls_click_attempted) {
                window.__tls_click_attempted = autoClickNode(/^Continue$|^CONTINUE$/i);
            }
        }
        else if (currentUrl.includes("appointment-booking")) {
            // 阶段 5: 核心监控页面
            if(statusEl && statusEl.innerText.includes("流程")) {
                statusEl.innerText = "🟢 RPA: 抵达日历，启动交接中...";
            }
            if (!pageCheckDone) {
                pageCheckDone = true;
                retryCount = 0; 
                window.__tls_logout_handled = false; 
                setTimeout(checkSlots, 5000); 
            }
        }
        else if (isBaseUrl) {
            // 🌟 阶段 1: 始发地 Base URL (智能探测登录状态)
            window.__tls_logout_handled = false; 
            
            if (!window.__tls_click_attempted) {
                // 1. 如果菜单已展开，直接尝试点击 My application
                if (autoClickNode(/^My application$|^My Application$/i)) {
                    if(statusEl) statusEl.innerText = "🔄 流程 1: 已成功点击 My application...";
                    window.__tls_click_attempted = true;
                } 
                // 2. 如果没登录，直接点击 LOG IN
                else if (autoClickNode(/^LOG IN$|^Log in$/i)) {
                    if(statusEl) statusEl.innerText = "🔄 流程 1: 正在自动点击 LOG IN...";
                    window.__tls_click_attempted = true;
                }
                // 3. 既没有 My application，也没有 LOG IN，说明已登录但菜单没展开
                else if (!window.__tls_menu_opened) {
                    // 寻找右上角的用户头像按钮
                    const userBtn = document.querySelector('[data-testid="user-button"]') || document.querySelector('[aria-label="User icon"]');
                    if (userBtn) {
                        const clickableParent = userBtn.closest('div[role="listitem"]') || userBtn.closest('button') || userBtn;
                        clickableParent.click();
                        window.__tls_menu_opened = true; // 标记菜单已展开，等待下一秒自动被上面的步骤 1 捕获
                        if(statusEl) statusEl.innerText = "🔄 流程 1: 检测到已登录，正在展开用户菜单...";
                    }
                }
            }
        }
        else if (currentUrl.endsWith("/en-us") || currentUrl.endsWith("/en-us/")) {
            // 异常跌落到最首页
            if(statusEl) statusEl.innerText = "🔄 异常跌落，尝试返回 Base URL...";
            window.location.href = "https://visas-fr.tlscontact.com/en-us/country/gb/vac/gbLON2fr";
        }
        else {
            if(statusEl) statusEl.innerText = "⚠️ 当前页面不在 RPA 知识库中";
        }

    }, 1000); 

})();