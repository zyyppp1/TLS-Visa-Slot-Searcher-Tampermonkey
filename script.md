// ==UserScript==
// @name         TLS Visa Monitor (法国签证监控) - V5.7 完美播报版
// @namespace    http://tampermonkey.net/
// @version      5.7
// @description  引入数据清洗引擎，按具体日期与号源类型进行分组排序，提供最清晰的 Telegram 报表与美化的本地快照！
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
    const ANCHOR_KEYWORDS = ["Select a slot", "Your appointment time is", "Your appointment time is:"]; 
    const EXPIRE_KEYWORDS = ["Session expired", "session has expired", "log in again"];
    const CF_BLOCK_KEYWORDS = ["Error 1015", "You are being rate limited", "banned you temporarily"];
    
    let pageCheckDone = false; 
    let retryCount = 0;
    let lastUrl = ""; 
    let countdownRemain = 0; 
    let wakeLockAudioCtx = null;

    // ================== 1. 静音音频防休眠引擎 & Worker ==================

    function enableNoSleep() {
        if (wakeLockAudioCtx) return; 
        try {
            const AudioContext = window.AudioContext || window.webkitAudioContext;
            wakeLockAudioCtx = new AudioContext();
            const buffer = wakeLockAudioCtx.createBuffer(1, 1, 22050);
            const source = wakeLockAudioCtx.createBufferSource();
            source.buffer = buffer;
            source.loop = true; 
            source.connect(wakeLockAudioCtx.destination);
            source.start(0);
        } catch (e) {}
    }

    const workerCode = `
        let timer = null;
        self.onmessage = function(e) {
            if (e.data === 'start') {
                if (timer) clearInterval(timer);
                timer = setInterval(() => { self.postMessage('tick'); }, 1000);
            } else if (e.data === 'stop') {
                clearInterval(timer);
                timer = null;
            }
        };
    `;
    const blob = new Blob([workerCode], { type: 'application/javascript' });
    const workerUrl = URL.createObjectURL(blob);
    const heartbeatWorker = new Worker(workerUrl);

    heartbeatWorker.onmessage = function(e) {
        if (e.data === 'tick') engineHeartbeat(); 
    };
    heartbeatWorker.postMessage('start');

    // ================== 2. 基础功能、日志与 JSON 拦截模块 ==================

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
        } catch (e) {}
        return null;
    }

    function appendRuntimeLog(actionType, details = {}) {
        let logs = [];
        try { logs = JSON.parse(GM_getValue('tls_runtime_logs', '[]')); } catch (e) { logs = []; }
        const now = new Date();
        logs.push({ timestamp: now.toISOString(), localTime: now.toLocaleTimeString(), action: actionType, ...details });
        if (logs.length > 500) logs = logs.slice(-500);
        GM_setValue('tls_runtime_logs', JSON.stringify(logs));
    }

    // 🌟 核心：将清洗后的数据存入快照
    function saveSnapshot(htmlContent, monthName, cleanData) {
        let snapshots = [];
        try { snapshots = JSON.parse(GM_getValue('tls_snapshots', '[]')); } catch (e) { snapshots = []; }
        let fixedHtml = htmlContent.replace('<head>', '<head><base href="https://visas-fr.tlscontact.com/">');
        snapshots.push({ time: new Date().toLocaleString(), month: monthName, html: fixedHtml, jsonData: cleanData });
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
            let listHtml = `<h2 style="color: #d32f2f; font-family: sans-serif; padding: 20px;">📸 TLS 发现名额历史快照 (已清洗排序)</h2>`;
            listHtml += `<ul style="line-height: 2; font-family: sans-serif;">`;
            snapshots.forEach((s, idx) => {
                win[`snapshot_html_${idx}`] = s.html;
                
                // 🌟 核心：用 HTML 优美地渲染结构化数据
                let jsonHtml = "";
                if (s.jsonData && Object.keys(s.jsonData).length > 0) {
                    for (let date in s.jsonData) {
                        jsonHtml += `<div style="margin-bottom: 12px; padding-bottom: 8px; border-bottom: 1px solid #333;">
                            <strong style="color: #fff; font-size: 15px;">🗓 ${date}</strong><br/>`;
                        if (s.jsonData[date].Standard) {
                            jsonHtml += `<span style="color: #4CAF50;">🟢 Standard (免费): ${s.jsonData[date].Standard.join(', ')}</span><br/>`;
                        }
                        if (s.jsonData[date].Prime) {
                            jsonHtml += `<span style="color: #FF9800;">🟠 Prime (高价): ${s.jsonData[date].Prime.join(', ')}</span><br/>`;
                        }
                        jsonHtml += `</div>`;
                    }
                } else {
                    jsonHtml = "<span style='color: #888;'>无有效结构化数据 (可能源于 DOM 异常兜底)</span>";
                }

                listHtml += `<li>
                    <a href="#" style="color: #1976d2; font-weight: bold; text-decoration: none; font-size: 16px;" onclick="document.open(); document.write(window['snapshot_html_${idx}']); document.close(); return false;">👉 点击还原案发现场 [${s.time}] - 疑似月份: ${s.month}</a>
                    <div style="background: #1e1e1e; color: #d4d4d4; padding: 15px; margin: 10px 0 25px 0; border-radius: 8px; font-family: monospace; max-height: 250px; overflow-y: auto; box-shadow: inset 0 2px 4px rgba(0,0,0,0.5);">
                        ${jsonHtml}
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
            win.document.body.innerHTML = `<h2 style="color: #4CAF50;">TLS 运行日志</h2><hr style="border-color:#333;"/><pre style="white-space: pre-wrap; word-wrap: break-word;">${JSON.stringify(logs, null, 4)}</pre>`;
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
            osc.type = 'square';
            osc.frequency.setValueAtTime(frequency, ctx.currentTime); 
            const gainNode = ctx.createGain();
            gainNode.gain.value = 0.05; 
            osc.connect(gainNode);
            gainNode.connect(ctx.destination);
            osc.start();
            osc.stop(ctx.currentTime + durationSeconds); 
        } catch (e) {}
    }

    function getCleanPageText() {
        let text = "";
        let walker = document.createTreeWalker(document.body, NodeFilter.SHOW_TEXT, {
            acceptNode: function(node) {
                const tag = node.parentNode ? node.parentNode.tagName : "";
                if (tag === 'SCRIPT' || tag === 'STYLE' || tag === 'NOSCRIPT') return NodeFilter.FILTER_REJECT; 
                return NodeFilter.FILTER_ACCEPT;
            }
        });
        let node;
        while (node = walker.nextNode()) text += node.nodeValue + " ";
        return text;
    }

    function timeToMinutes(timeStr) {
        let parts = timeStr.split(':');
        return parseInt(parts[0], 10) * 60 + parseInt(parts[1], 10);
    }

    function autoClickNode(regexText) {
        const tags = ['button', 'a', 'span', 'p', 'div'];
        for (const tag of tags) {
            const els = Array.from(document.querySelectorAll(tag));
            for (const el of els) {
                if (el.textContent && regexText.test(el.textContent.trim()) && !el.disabled) {
                    const hasMatchingChild = Array.from(el.children).some(c => c.textContent && regexText.test(c.textContent.trim()));
                    if (!hasMatchingChild) {
                        el.click(); 
                        return true;
                    }
                }
            }
        }
        return false;
    }

    // ================== 3. DOM 解析引擎 ==================

    function parseAvailableSlots() {
        let standard = [];
        let prime = [];
        let standardNodes = [];
        let primeNodes = [];

        const buttons = Array.from(document.querySelectorAll('button')).filter(btn => {
            const txt = btn.textContent || "";
            return /\d{2}:\d{2}/.test(txt); 
        });

        buttons.forEach(btn => {
            if (btn.disabled) return;
            const testId = (btn.dataset.testid || "").toLowerCase();
            const textContent = (btn.textContent || "").toLowerCase();
            
            if (testId.includes('unavailable') || textContent.includes("unavailable")) return;

            const timeMatch = (btn.textContent || "").match(/(\d{2}:\d{2})/);
            if (!timeMatch) return;
            const time = timeMatch[1];
            
            const srSpan = btn.querySelector('.sr-only');
            const srText = srSpan ? srSpan.textContent.toLowerCase() : "";

            if (testId.includes('default') || srText.includes('standard')) {
                standard.push(time);
                standardNodes.push({ time, node: btn });
            } else {
                prime.push(time);
                primeNodes.push({ time, node: btn });
            }
        });

        return { standard, prime, standardNodes, primeNodes };
    }

    async function attemptAutoBooking(slotsInfo) {
        const acceptPrime = GM_getValue('tls_enable_autoprime', false);
        const prefStartMin = timeToMinutes(GM_getValue('tls_pref_start', '07:30'));
        const prefEndMin = timeToMinutes(GM_getValue('tls_pref_end', '15:30'));
        
        let candidates = [];
        slotsInfo.standardNodes.forEach(s => candidates.push({ ...s, type: "Standard (免费)" }));
        if (acceptPrime) {
            slotsInfo.primeNodes.forEach(p => candidates.push({ ...p, type: "Prime/Premium (高价)" }));
        }

        if (candidates.length === 0) return { success: false };
        candidates.sort((a, b) => timeToMinutes(a.time) - timeToMinutes(b.time));

        let target = null;
        let isPreferred = false;

        let preferredCandidate = candidates.find(c => {
            let m = timeToMinutes(c.time);
            return m >= prefStartMin && m <= prefEndMin;
        });

        if (preferredCandidate) {
            target = preferredCandidate;
            isPreferred = true;
        } else {
            target = candidates[0];
        }

        if (target) {
            if (!target.node.className.includes('--selected')) {
                target.node.click();
                await new Promise(r => setTimeout(r, 600)); 
            }

            const bookBtn = Array.from(document.querySelectorAll('button')).find(b => b.textContent && /Book your appointment/i.test(b.textContent) && !b.disabled);
            if (bookBtn) {
                appendRuntimeLog("AUTO_BOOKING_SUCCESS", { timeLocked: target.time, type: target.type, isPreferred: isPreferred });
                GM_setValue('is_running', false); 
                updateStatusUI();
                bookBtn.click();
                return { success: true, time: target.time, type: target.type, isPreferred: isPreferred };
            }
        }
        return { success: false };
    }

    // ================== 4. 核心监控逻辑 ==================

    async function checkSlots() {
        if (!GM_getValue('is_running', false)) return;

        const pageText = getCleanPageText();
        const pageHtml = document.documentElement.outerHTML; 
        const token = GM_getValue('tg_token', '');
        const chatId = GM_getValue('tg_chatid', '');
        const minSec = parseInt(GM_getValue('min_sec', 130)); 
        const maxSec = parseInt(GM_getValue('max_sec', 180)); 

        appendRuntimeLog("CHECK_PAGE_CONTENT", { retryCount: retryCount });

        if (GM_getValue('needs_first_test', false)) {
            appendRuntimeLog("FIRST_RUN_TEST", { action: "SEND_TEST_NOTIFICATION" });
            playAlertSound(0.5, 440); 
            sendTelegramAlert(token, chatId, "✅ **TLS RPA 引擎已启动！(V5.7 完美播报版)**\n全新数据清洗引擎已上线，将为您提供按日期排序的精准号源报表！"); 
            GM_setValue('needs_first_test', false); 
        }

        let slotsInfo = parseAvailableSlots();
        let slotsData = extractSlotsData(pageHtml); 
        
        let hasValidSlots = slotsInfo.standard.length > 0 || slotsInfo.prime.length > 0;
        let isPageShowingSlots = ANCHOR_KEYWORDS.some(kw => pageText.includes(kw)) && !pageText.includes(KEYWORD);
        let hasSlotsData = slotsData && Array.isArray(slotsData) && slotsData.length > 0;
        
        if (hasValidSlots || isPageShowingSlots || hasSlotsData) {
            retryCount = 0; 
            playAlertSound(3, 880); 
            
            const activeMonthEl = document.querySelector('.MonthSelector_--selected__5re9q');
            const foundMonth = activeMonthEl ? (activeMonthEl.textContent || "未知月份").trim() : "未知月份";
            
            // 🌟 核心：数据清洗与排版引擎
            let slotDetailsMsg = "";
            let cleanSnapshotData = {};

            if (hasSlotsData) {
                // 方案 A：如果有底层 JSON 数据，直接按全月日期重组排版！
                slotsData.forEach(dayObj => {
                    let sTimes = [];
                    let pTimes = [];
                    
                    if (dayObj.slots && Array.isArray(dayObj.slots)) {
                        dayObj.slots.forEach(s => {
                            // 判定 Standard：无标签、空数组、或者包含空字符串 ""
                            let isStd = !s.labels || s.labels.length === 0 || (s.labels.length === 1 && s.labels[0] === "");
                            if (isStd) sTimes.push(s.time);
                            else pTimes.push(s.time);
                        });
                    }

                    if (sTimes.length > 0 || pTimes.length > 0) {
                        cleanSnapshotData[dayObj.day] = {};
                        slotDetailsMsg += `\n🗓 **${dayObj.day}**\n`;
                        if (sTimes.length > 0) {
                            slotDetailsMsg += `   🟢 Standard (免费): ${sTimes.join(', ')}\n`;
                            cleanSnapshotData[dayObj.day].Standard = sTimes;
                        }
                        if (pTimes.length > 0) {
                            slotDetailsMsg += `   🟠 Prime (高价): ${pTimes.join(', ')}\n`;
                            cleanSnapshotData[dayObj.day].Prime = pTimes;
                        }
                    }
                });
            } else if (hasValidSlots) {
                // 方案 B (兜底)：如果没有底层 JSON，仅按当前页面解析 DOM 分类展示
                let fallbackDate = "当前选中日期 (DOM提取)";
                cleanSnapshotData[fallbackDate] = {};
                slotDetailsMsg += `\n🗓 **${fallbackDate}**\n`;
                if (slotsInfo.standard.length > 0) {
                    slotDetailsMsg += `   🟢 Standard (免费): ${slotsInfo.standard.join(', ')}\n`;
                    cleanSnapshotData[fallbackDate].Standard = slotsInfo.standard;
                }
                if (slotsInfo.prime.length > 0) {
                    slotDetailsMsg += `   🟠 Prime (高价): ${slotsInfo.prime.join(', ')}\n`;
                    cleanSnapshotData[fallbackDate].Prime = slotsInfo.prime;
                }
            } else {
                slotDetailsMsg = `\n⚠️ 发现未知类型号源页面特征，请速去浏览器查看！\n`;
            }

            // 保存清洗后的数据到快照
            saveSnapshot(pageHtml, foundMonth, cleanSnapshotData);

            let isAutoBookEnabled = GM_getValue('tls_enable_autobook', true);
            let tgMsg = `🎉 **法国签证有号了！**\n\n📅 发现月份: **${foundMonth}**\n`;
            
            // 将精美的报表附加到 TG 消息中
            tgMsg += slotDetailsMsg;

            if (isAutoBookEnabled && hasValidSlots) {
                let bookResult = await attemptAutoBooking(slotsInfo);
                if (bookResult.success) {
                    let matchTag = bookResult.isPreferred ? "⭐ 符合偏好" : "🔄 备选降级";
                    tgMsg += `\n🤖 **自动抢号 (${matchTag}):**\n已成功锁定 **${bookResult.time}** [${bookResult.type}]！请立刻前往电脑完成支付确认！\n`;
                    sendTelegramAlert(token, chatId, tgMsg);
                    GM_notification({ title: "🚨 抢号成功！", text: `锁定 ${bookResult.time}`, timeout: 15000 });
                    return; 
                } else {
                    tgMsg += `\n⚠️ **放弃跳转:** 放出的号源不符合您的 [时间/价格] 偏好，未执行自动锁定。\n`;
                }
            }
            
            tgMsg += `\n系统正继续保持横跳巡逻找新号！\n🔗 [点我立刻去浏览器](${window.location.href})`;
            sendTelegramAlert(token, chatId, tgMsg);
            
            countdownRemain = Math.floor(Math.random() * (maxSec - minSec + 1)) + minSec;
            
        } else if (pageText.includes(KEYWORD) || (slotsData && slotsData.length === 0)) {
            retryCount = 0; 
            countdownRemain = Math.floor(Math.random() * (maxSec - minSec + 1)) + minSec;
            appendRuntimeLog("NO_SLOTS_FOUND", { action: "WAITING_FOR_NEXT_MOVE", waitSeconds: countdownRemain });
        } else {
            retryCount++;
            let statusEl = document.getElementById('tls-status-text');
            if (retryCount <= 5) {
                if(statusEl) { statusEl.style.color = "#ffa500"; statusEl.innerText = `⏳ 等待数据加载 (${retryCount}/5)...`; }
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

    // ================== 5. 全局 UI 与 路由引擎 ==================

    function updateStatusUI() {
        const statusEl = document.getElementById('tls-status-text');
        const btnStart = document.getElementById('tls-btn-start');
        const btnStop = document.getElementById('tls-btn-stop');
        if (!statusEl) return;
        
        const isRunning = GM_getValue('is_running', false);
        if (isRunning) {
            if (!statusEl.innerText.includes("1015")) statusEl.style.color = "#4CAF50";
            btnStart.style.opacity = "0.5"; btnStop.style.opacity = "1";
        } else {
            if (!statusEl.innerText.includes("❌")) {
                statusEl.innerText = "状态: 🔴 已暂停 / 待启动";
                statusEl.style.color = "#f44336";
            }
            btnStart.style.opacity = "1"; btnStop.style.opacity = "0.5";
        }
    }

    function createUI() {
        if (document.getElementById('tls-monitor-panel')) return;

        const isMinimized = GM_getValue('tls_ui_minimized', false);
        const uiTop = GM_getValue('tls_ui_top', '');
        const uiLeft = GM_getValue('tls_ui_left', '20px');
        const uiBottom = uiTop ? 'auto' : '20px'; 

        const panel = document.createElement('div');
        panel.id = 'tls-monitor-panel';
        panel.style = `position:fixed; z-index:9999999; background:white; border:2px solid #0a308f; border-radius:8px; width:280px; box-shadow: 0 4px 15px rgba(0,0,0,0.2); font-family:sans-serif; color:#333; overflow:hidden; left:${uiLeft}; top:${uiTop}; bottom:${uiBottom};`;
        
        panel.innerHTML = `
            <div id="tls-drag-handle" style="background:#0a308f; color:white; padding:10px 15px; cursor:move; display:flex; justify-content:space-between; align-items:center; user-select:none; border-top-left-radius: 4px; border-top-right-radius: 4px;">
                <span style="font-size:15px; font-weight:bold; letter-spacing: 0.5px;">🇫🇷 TLS RPA 引擎</span>
                <span id="tls-btn-min" style="cursor:pointer; font-weight:bold; font-size:18px; line-height: 1; padding: 0 5px;" title="折叠/展开">${isMinimized ? '+' : '−'}</span>
            </div>
            
            <div id="tls-panel-content" style="padding:15px; display:${isMinimized ? 'none' : 'block'};">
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
                
                <div style="margin-bottom:8px; display:flex; justify-content:space-between; align-items:center;">
                    <label style="font-size:12px; font-weight:bold;">偏好时段:</label>
                    <div style="display:flex; gap:5px;">
                        <input id="tls-pref-start" type="time" value="${GM_getValue('tls_pref_start', '07:30')}" style="padding:2px; border:1px solid #ccc; border-radius:4px; width:75px; font-size:12px;">
                        <span style="color:#666;">-</span>
                        <input id="tls-pref-end" type="time" value="${GM_getValue('tls_pref_end', '15:30')}" style="padding:2px; border:1px solid #ccc; border-radius:4px; width:75px; font-size:12px;">
                    </div>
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
                <div id="tls-status-text" style="font-size:13px; font-weight:bold; text-align:center; padding-top: 5px; border-top: 1px dashed #eee;">状态: 加载中...</div>
            </div>
        `;
        document.body.appendChild(panel);

        const handle = document.getElementById('tls-drag-handle');
        const minBtn = document.getElementById('tls-btn-min');
        const content = document.getElementById('tls-panel-content');
        let isDragging = false, startX, startY, initialLeft, initialTop;

        minBtn.onclick = (e) => {
            e.stopPropagation(); 
            if (content.style.display === 'none') {
                content.style.display = 'block'; minBtn.innerText = '−'; GM_setValue('tls_ui_minimized', false);
            } else {
                content.style.display = 'none'; minBtn.innerText = '+'; GM_setValue('tls_ui_minimized', true);
            }
        };

        handle.addEventListener('mousedown', (e) => {
            if (e.target.id === 'tls-btn-min') return;
            isDragging = true; startX = e.clientX; startY = e.clientY;
            const rect = panel.getBoundingClientRect();
            initialLeft = rect.left; initialTop = rect.top;
            panel.style.bottom = 'auto'; panel.style.right = 'auto';
            document.addEventListener('mousemove', onMouseMove);
            document.addEventListener('mouseup', onMouseUp);
        });

        function onMouseMove(e) {
            if (!isDragging) return;
            let newLeft = Math.max(0, Math.min(window.innerWidth - panel.offsetWidth, initialLeft + (e.clientX - startX)));
            let newTop = Math.max(0, Math.min(window.innerHeight - panel.offsetHeight, initialTop + (e.clientY - startY)));
            panel.style.left = `${newLeft}px`; panel.style.top = `${newTop}px`;
        }

        function onMouseUp() {
            isDragging = false;
            document.removeEventListener('mousemove', onMouseMove); document.removeEventListener('mouseup', onMouseUp);
            GM_setValue('tls_ui_left', panel.style.left); GM_setValue('tls_ui_top', panel.style.top);
        }

        document.getElementById('tls-btn-start').onclick = () => {
            enableNoSleep();
            GM_setValue('tg_token', document.getElementById('tls-token').value.trim());
            GM_setValue('tg_chatid', document.getElementById('tls-chatid').value.trim());
            GM_setValue('min_sec', parseInt(document.getElementById('tls-min').value));
            GM_setValue('max_sec', parseInt(document.getElementById('tls-max').value));
            GM_setValue('tls_max_depth', parseInt(document.getElementById('tls-depth').value));
            GM_setValue('tls_enable_autobook', document.getElementById('tls-autobook').checked); 
            GM_setValue('tls_enable_autoprime', document.getElementById('tls-autoprime').checked); 
            GM_setValue('tls_pref_start', document.getElementById('tls-pref-start').value); 
            GM_setValue('tls_pref_end', document.getElementById('tls-pref-end').value); 
            GM_setValue('tls_current_depth', 0);
            GM_setValue('tls_direction', 1); 
            GM_setValue('is_running', true);
            GM_setValue('needs_first_test', true); 
            
            updateStatusUI();
            window.__tls_click_attempted = false; window.__tls_menu_opened = false; pageCheckDone = false; lastUrl = window.location.href; 
            GM_setValue('tls_auth_alerted', false); window.__tls_cf_alerted = false; 

            if (window.location.href.includes("appointment-booking")) {
                pageCheckDone = true; 
                let statusEl = document.getElementById('tls-status-text');
                if (statusEl) statusEl.innerText = "🟢 RPA: 正在检视当前页面...";
                checkSlots(); 
            }
        };

        document.getElementById('tls-btn-stop').onclick = () => {
            GM_setValue('is_running', false); updateStatusUI();
        };

        document.getElementById('tls-btn-log').onclick = () => openLogViewer();
        document.getElementById('tls-btn-snapshot').onclick = () => openSnapshotViewer();
        updateStatusUI();
    }

    function engineHeartbeat() {
        const currentUrl = window.location.href;
        
        if (currentUrl !== lastUrl) {
            window.__tls_click_attempted = false;
            window.__tls_menu_opened = false;
            lastUrl = currentUrl;
        }

        createUI(); 

        const isRunning = GM_getValue('is_running', false);
        if (!isRunning) return;

        const pageText = getCleanPageText();
        const statusEl = document.getElementById('tls-status-text');

        // --- 0. Cloudflare 拦截 ---
        const isCloudflareBlocked = CF_BLOCK_KEYWORDS.some(kw => pageText.includes(kw));
        if (isCloudflareBlocked) {
            if (window.__tls_cf_alerted) return; 
            window.__tls_cf_alerted = true;
            const token = GM_getValue('tg_token', '');
            const chatId = GM_getValue('tg_chatid', '');
            sendTelegramAlert(token, chatId, `🚨 **高危报警：IP 暂时被封禁！**\n\n检测到 Cloudflare Error 1015。\n**脚本已紧急停机！** 绝对不要手动刷新页面！`);
            playAlertSound(5, 440); 
            GM_setValue('is_running', false); updateStatusUI();
            if (statusEl) { statusEl.style.color = "#FF0000"; statusEl.innerText = `❌ Error 1015: 已紧急停机！`; }
            return; 
        }

        // --- 1. 掉线处理 ---
        const isBaseUrl = currentUrl.endsWith("/vac/gbLON2fr") || currentUrl.endsWith("/vac/gbLON2fr/");
        const isExpiredText = EXPIRE_KEYWORDS.some(kw => pageText.includes(kw));

        if (!currentUrl.includes("i2-auth") && !isBaseUrl && isExpiredText) {
            if (window.__tls_logout_handled) return; 
            window.__tls_logout_handled = true;
            window.location.href = "https://visas-fr.tlscontact.com/en-us/country/gb/vac/gbLON2fr";
            return;
        }

        // --- 2. 路由状态机逻辑 ---
        if (currentUrl.includes("i2-auth.visas-fr.tlscontact.com")) {
            if(statusEl) statusEl.innerText = "🟡 流程 2: 等待您完成验证码与登录...";
            if (!GM_getValue('tls_auth_alerted', false)) {
                const token = GM_getValue('tg_token', ''); const chatId = GM_getValue('tg_chatid', '');
                sendTelegramAlert(token, chatId, `⚠️ **人工验证提醒**\n系统已抵达登录拦截页。\n\n请尽快在电脑上完成验证码，脚本将在您登录后自动接管后续所有流程！\n🔗 [点击前往](${currentUrl})`);
                playAlertSound(3, 440); GM_setValue('tls_auth_alerted', true);
            }
        } 
        else if (currentUrl.includes("/travel-groups")) {
            if(statusEl) statusEl.innerText = "🔄 流程 3: 正在自动点击 Select...";
            if (!window.__tls_click_attempted) {
                if (autoClickNode(/^Select\b|^SELECT\b/i)) {
                    window.__tls_click_attempted = true;
                    self.__misfire_counter = (self.__misfire_counter || 0) + 1;
                    if (self.__misfire_counter > 4) { window.__tls_click_attempted = false; self.__misfire_counter = 0; }
                }
            }
            GM_setValue('tls_auth_alerted', false);
        }
        else if (currentUrl.includes("/workflow/service-level")) {
            if(statusEl) statusEl.innerText = "🔄 流程 4A (空号流): 正在自动跳过 Service Level...";
            if (!window.__tls_click_attempted) {
                if (autoClickNode(/^Continue\b|^CONTINUE\b/i)) {
                    window.__tls_click_attempted = true;
                    self.__misfire_counter = (self.__misfire_counter || 0) + 1;
                    if (self.__misfire_counter > 4) { window.__tls_click_attempted = false; self.__misfire_counter = 0; }
                }
            }
            GM_setValue('tls_auth_alerted', false);
        }
        else if (currentUrl.includes("/workflow/application-summary")) {
            if(statusEl) statusEl.innerText = "🔄 流程 4B (改签流): 正在请求改签权限...";
            
            const yesBtn = Array.from(document.querySelectorAll('button')).find(b => 
                b.textContent && /Yes|YES/i.test(b.textContent.trim()) && b.className.includes('text-red-500')
            );
            const changeBtn = document.getElementById('btn-change-appointment');

            if (!window.__tls_click_attempted) {
                if (yesBtn) {
                    yesBtn.click();
                    window.__tls_click_attempted = true;
                    self.__misfire_counter = 0; 
                } else if (changeBtn) {
                    changeBtn.click();
                    window.__tls_click_attempted = true;
                    self.__misfire_counter = 3; 
                }
            } else {
                self.__misfire_counter = (self.__misfire_counter || 0) + 1;
                if (self.__misfire_counter > 4) {
                    window.__tls_click_attempted = false;
                    self.__misfire_counter = 0;
                }
            }
            GM_setValue('tls_auth_alerted', false);
        }
        else if (currentUrl.includes("appointment-booking")) {
            GM_setValue('tls_auth_alerted', false);
            if (!pageCheckDone) {
                if (typeof self.__initial_wait === 'undefined') self.__initial_wait = 5;
                if (self.__initial_wait > 0) {
                    if(statusEl) statusEl.innerText = `🟢 RPA: 抵达日历，等待渲染... (${self.__initial_wait}s)`;
                    self.__initial_wait--;
                } else {
                    pageCheckDone = true; retryCount = 0; delete self.__initial_wait; checkSlots(); 
                }
            } else if (countdownRemain > 0) {
                if(statusEl) { statusEl.style.color = "#4CAF50"; statusEl.innerText = `🟢 监控中 | 倒计时 ${countdownRemain}s 后翻页`; }
                countdownRemain--;
                if (countdownRemain === 0) patrolToNextMonth();
            }
        }
        else if (isBaseUrl) {
            window.__tls_logout_handled = false; 
            if (!window.__tls_click_attempted) {
                if (autoClickNode(/^My application\b|^My Application\b/i)) {
                    if(statusEl) statusEl.innerText = "🔄 流程 1: 已成功点击 My application...";
                    window.__tls_click_attempted = true;
                    self.__misfire_counter = (self.__misfire_counter || 0) + 1;
                    if (self.__misfire_counter > 4) { window.__tls_click_attempted = false; self.__misfire_counter = 0; }
                } else if (autoClickNode(/^LOG IN\b|^Log in\b/i)) {
                    if(statusEl) statusEl.innerText = "🔄 流程 1: 正在自动点击 LOG IN...";
                    window.__tls_click_attempted = true;
                    self.__misfire_counter = (self.__misfire_counter || 0) + 1;
                    if (self.__misfire_counter > 4) { window.__tls_click_attempted = false; self.__misfire_counter = 0; }
                } else if (!window.__tls_menu_opened) {
                    const userBtn = document.querySelector('[data-testid="user-button"]') || document.querySelector('[aria-label="User icon"]');
                    if (userBtn) {
                        const clickableParent = userBtn.closest('div[role="listitem"]') || userBtn.closest('button') || userBtn;
                        clickableParent.click();
                        window.__tls_menu_opened = true; 
                        if(statusEl) statusEl.innerText = "🔄 流程 1: 检测到已登录，正在展开用户菜单...";
                    }
                }
            }
        }
        else if (currentUrl.endsWith("/en-us") || currentUrl.endsWith("/en-us/")) {
            if(statusEl) statusEl.innerText = "🔄 异常跌落，尝试返回 Base URL...";
            window.location.href = "https://visas-fr.tlscontact.com/en-us/country/gb/vac/gbLON2fr";
        }
        else {
            if(statusEl) statusEl.innerText = "⚠️ 当前页面不在 RPA 知识库中";
        }
    }

})();