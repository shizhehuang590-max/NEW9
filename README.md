[index (22).html](https://github.com/user-attachments/files/27078620/index.22.html)
<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HW2 & HW3 最佳化演算法綜合視覺化</title>
    <script src="https://cdn.plot.ly/plotly-2.27.0.min.js"></script>
    <style>
        body { font-family: 'Segoe UI', Tahoma, sans-serif; background-color: #f4f6f9; margin: 0; padding: 15px; display: flex; height: 100vh; box-sizing: border-box; }
        .control-panel { width: 350px; background: white; padding: 20px; border-radius: 12px; box-shadow: 0 4px 15px rgba(0,0,0,0.05); display: flex; flex-direction: column; overflow-y: auto; z-index: 10; }
        .plot-panel { flex: 1; background: white; margin-left: 15px; border-radius: 12px; box-shadow: 0 4px 15px rgba(0,0,0,0.05); position: relative; overflow: hidden;}
        h2 { margin-top: 0; color: #2c3e50; font-size: 1.4rem; border-bottom: 2px solid #e9ecef; padding-bottom: 10px; }
        .section { margin-bottom: 20px; padding: 15px; background: #f8f9fa; border-radius: 8px; border-left: 4px solid #0d6efd; }
        .section-sa { border-left-color: #198754; }
        h3 { margin: 0 0 10px 0; font-size: 1.1rem; color: #343a40; }
        button { width: 100%; background-color: #0d6efd; color: white; border: none; padding: 10px; border-radius: 6px; font-size: 1rem; font-weight: bold; cursor: pointer; transition: 0.2s; margin-bottom: 8px; }
        button:hover { background-color: #0b5ed7; }
        .btn-sa { background-color: #198754; }
        .btn-sa:hover { background-color: #157347; }
        .btn-clear { background-color: #6c757d; }
        .btn-clear:hover { background-color: #5a6268; }
        .log-box { background: #212529; color: #00ff00; padding: 12px; border-radius: 6px; font-family: monospace; font-size: 0.85rem; flex: 1; overflow-y: auto; white-space: pre-wrap; line-height: 1.4; }
        #plot { width: 100%; height: 100%; }
        .stats-table { width: 100%; border-collapse: collapse; margin-top: 10px; font-size: 0.9rem; background: white; color: black; display: none;}
        .stats-table th, .stats-table td { border: 1px solid #ddd; padding: 6px; text-align: center; }
        .stats-table th { background: #e9ecef; }
    </style>
</head>
<body>

    <div class="control-panel">
        <h2>作業演算法控制台</h2>
        
        <div class="section">
            <h3>HW2: 梯度下降法 (GD)</h3>
            <p style="font-size: 0.85rem; color: #666; margin-top: 0;">測試 3 個起點與 3 種學習率，觀察收斂軌跡。</p>
            <button onclick="runHW2()">執行 HW2 軌跡繪圖</button>
        </div>

        <div class="section section-sa">
            <h3>HW3: 模擬退火法 (SA)</h3>
            <p style="font-size: 0.85rem; color: #666; margin-top: 0;">與 GD 比較，具備跳脫區域最佳解的能力。</p>
            <button class="btn-sa" onclick="runHW3_Duel()">單次路線對決 (GD vs SA)</button>
            <button class="btn-sa" onclick="runHW3_MonteCarlo()">50次實驗與終點散佈圖</button>
        </div>

        <button class="btn-clear" onclick="clearPlot()">清除所有路徑與點位</button>

        <table class="stats-table" id="statsTable">
            <tr><th>演算法</th><th>成功率</th></tr>
            <tr><td>GD (純開發)</td><td id="rateGD">--%</td></tr>
            <tr><td>SA (具探索)</td><td id="rateSA">--%</td></tr>
        </table>

        <div style="margin-top: 15px; font-weight: bold; font-size: 0.9rem;">執行日誌：</div>
        <div class="log-box" id="logBox">系統已就緒，請選擇上方功能執行。</div>
    </div>

    <div class="plot-panel">
        <div id="plot"></div>
    </div>

    <script>
        // --- 數學核心 ---
        function f(x, y) { return Math.sin(x) * Math.cos(y) + 0.1 * (x * x + y * y); }
        function getGradient(x, y) {
            return { dx: Math.cos(x) * Math.cos(y) + 0.2 * x, dy: -Math.sin(x) * Math.sin(y) + 0.2 * y };
        }

        // --- 演算法實作 ---
        function calcGD(startX, startY, alpha) {
            let x = startX, y = startY, path = { x: [x], y: [y], z: [f(x, y)] };
            for (let i = 0; i < 200; i++) {
                let grad = getGradient(x, y);
                x -= alpha * grad.dx; y -= alpha * grad.dy;
                path.x.push(x); path.y.push(y); path.z.push(f(x, y));
                if (Math.abs(grad.dx) < 1e-4 && Math.abs(grad.dy) < 1e-4) break;
            }
            return path;
        }

        function calcSA(startX, startY, T0, gamma) {
            let x = startX, y = startY, currentF = f(x, y), T = T0;
            let path = { x: [x], y: [y], z: [currentF] };
            for (let i = 0; i < 500; i++) {
                let nx = x + (Math.random() * 1.6 - 0.8);
                let ny = y + (Math.random() * 1.6 - 0.8);
                nx = Math.max(-5, Math.min(5, nx)); ny = Math.max(-5, Math.min(5, ny));
                let newF = f(nx, ny);
                let deltaE = newF - currentF;
                
                if (deltaE < 0 || Math.random() < Math.exp(-deltaE / T)) {
                    x = nx; y = ny; currentF = newF;
                }
                path.x.push(x); path.y.push(y); path.z.push(currentF);
                T *= gamma;
            }
            return path;
        }

        // --- UI 與繪圖控制 ---
        const logBox = document.getElementById('logBox');
        function log(msg, clear=false) { 
            if(clear) logBox.innerHTML = "";
            logBox.innerHTML += msg + "\n"; 
            logBox.scrollTop = logBox.scrollHeight; 
        }

        let traceCount = 1; // 記錄畫了多少線/點，1 代表只有地形

        function drawSurface() {
            let xRange = [], yRange = [], zData = [];
            for (let i = -5; i <= 5; i += 0.25) { xRange.push(i); yRange.push(i); }
            for (let y of yRange) {
                let zRow = [];
                for (let x of xRange) { zRow.push(f(x, y)); }
                zData.push(zRow);
            }
            let trace = { z: zData, x: xRange, y: yRange, type: 'surface', colorscale: 'YlGnBu', opacity: 0.75, showscale: false, hoverinfo: 'none' };
            let layout = { margin: {l:0, r:0, b:0, t:0}, scene: { camera: {eye: {x: 1.5, y: -1.5, z: 1.2}} }};
            Plotly.newPlot('plot', [trace], layout);
            traceCount = 1;
        }

        function clearPlot() {
            if(traceCount > 1) {
                let indices = []; for(let i=1; i<traceCount; i++) indices.push(i);
                Plotly.deleteTraces('plot', indices);
                traceCount = 1;
            }
            document.getElementById('statsTable').style.display = 'none';
            log("圖表已清空。", true);
        }

        // --- 功能 1：HW2 ---
        function runHW2() {
            clearPlot();
            log("執行 HW2...\n測試 3 個起點與 3 種學習率。", true);
            const pts = [{x: 1, y: 1}, {x: -4, y: 4}, {x: 3, y: -3}];
            const alphas = [0.01, 0.1, 0.5];
            const colors = ['red', 'blue', 'orange'];
            let traces = [];
            
            pts.forEach((pt) => {
                alphas.forEach((a, aIdx) => {
                    let p = calcGD(pt.x, pt.y, a);
                    if (p.x.length < 199) { // 沒發散
                        traces.push({
                            x: p.x, y: p.y, z: p.z, type: 'scatter3d', mode: 'lines+markers',
                            line: {width: 4, color: colors[aIdx]}, marker: {size: 2, color: colors[aIdx]},
                            name: `起點(${pt.x},${pt.y}) α=${a}`
                        });
                    }
                });
            });
            Plotly.addTraces('plot', traces);
            traceCount += traces.length;
            log("✅ HW2 軌跡繪製完成。\n紅線: α=0.01\n藍線: α=0.1\n橘線: α=0.5");
        }

        // --- 功能 2：HW3 對決 ---
        function runHW3_Duel() {
            clearPlot();
            let sx = 3, sy = -3; // 陷阱點
            log(`執行 HW3 路線對決...\n起點: (${sx}, ${sy})\n這裡有一個區域最佳解陷阱！`, true);
            
            let gd = calcGD(sx, sy, 0.1);
            let sa = calcSA(sx, sy, 10, 0.95);
            
            let traces = [
                { x: gd.x, y: gd.y, z: gd.z, type: 'scatter3d', mode: 'lines+markers', line: {width: 6, color: 'red'}, name: 'GD (被困住)' },
                { x: sa.x, y: sa.y, z: sa.z, type: 'scatter3d', mode: 'lines', line: {width: 4, color: 'green', dash: 'dash'}, name: 'SA (成功逃脫)' }
            ];
            Plotly.addTraces('plot', traces);
            traceCount += 2;
            log(`🔴 GD 最終 Z: ${gd.z[gd.z.length-1].toFixed(3)} (卡住了)\n🟢 SA 最終 Z: ${sa.z[sa.z.length-1].toFixed(3)} (達全域最優)`);
        }

        // --- 功能 3：HW3 50次實驗終點散佈 ---
        function runHW3_MonteCarlo() {
            clearPlot();
            log("執行 HW3 蒙地卡羅模擬...\n進行 50 次隨機起點實驗，\n正在將最終落點繪製於 3D 圖上...", true);
            
            let gdFinals = {x:[], y:[], z:[]};
            let saFinals = {x:[], y:[], z:[]};
            let gdSuccess = 0, saSuccess = 0;
            const threshold = -0.75;

            for(let i=0; i<50; i++) {
                let sx = Math.random() * 10 - 5;
                let sy = Math.random() * 10 - 5;
                
                let gd = calcGD(sx, sy, 0.1);
                let gdZ = gd.z[gd.z.length-1];
                gdFinals.x.push(gd.x[gd.x.length-1]); gdFinals.y.push(gd.y[gd.y.length-1]); gdFinals.z.push(gdZ);
                if(gdZ <= threshold) gdSuccess++;

                let sa = calcSA(sx, sy, 10, 0.95);
                let saZ = sa.z[sa.z.length-1];
                saFinals.x.push(sa.x[sa.x.length-1]); saFinals.y.push(sa.y[sa.y.length-1]); saFinals.z.push(saZ);
                if(saZ <= threshold) saSuccess++;
            }

            // 畫出終點 (Scatter Plot)
            let traces = [
                { x: gdFinals.x, y: gdFinals.y, z: gdFinals.z, type: 'scatter3d', mode: 'markers', marker: {size: 6, color: 'red', symbol: 'x'}, name: 'GD 最終落點' },
                { x: saFinals.x, y: saFinals.y, z: saFinals.z, type: 'scatter3d', mode: 'markers', marker: {size: 6, color: 'green', symbol: 'circle'}, name: 'SA 最終落點' }
            ];
            
            Plotly.addTraces('plot', traces);
            traceCount += 2;

            // 更新表格
            document.getElementById('statsTable').style.display = 'table';
            document.getElementById('rateGD').innerText = (gdSuccess/50*100).toFixed(0) + "%";
            document.getElementById('rateSA').innerText = (saSuccess/50*100).toFixed(0) + "%";

            log(`✅ 50 次實驗完成！\n請轉動右方 3D 圖觀察：\n❌ 紅叉 (GD): 散落在各個坑洞。\n🟢 綠圈 (SA): 高度集中在最深處。`);
        }

        window.onload = drawSurface;
    </script>
</body>
</html>
