<!DOCTYPE html>
<html lang="zh-CN" data-theme="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>卡密验证系统</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background: #0f172a;
            color: #f1f5f9;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
        }
        
        .container {
            max-width: 1200px;
            width: 100%;
            padding: 2rem;
        }
        
        .card {
            background: #1e293b;
            border-radius: 12px;
            border: 1px solid #334155;
            padding: 2rem;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.3);
        }
        
        h1 {
            color: #3b82f6;
            margin-bottom: 2rem;
            text-align: center;
        }
        
        .card-form {
            display: grid;
            gap: 1.5rem;
        }
        
        .form-group {
            display: grid;
            gap: 0.5rem;
        }
        
        label {
            color: #94a3b8;
            font-size: 0.875rem;
        }
        
        .input {
            width: 100%;
            padding: 0.75rem 1rem;
            border: 1px solid #334155;
            border-radius: 8px;
            background: #334155;
            color: #f1f5f9;
            font-size: 0.875rem;
        }
        
        .input:focus {
            outline: none;
            border-color: #3b82f6;
        }
        
        .btn {
            padding: 0.75rem 1.5rem;
            border-radius: 8px;
            border: none;
            font-size: 0.875rem;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.2s;
        }
        
        .btn-primary {
            background: #3b82f6;
            color: white;
        }
        
        .btn-primary:hover {
            background: #2563eb;
        }
        
        .btn-success {
            background: #22c55e;
            color: white;
        }
        
        .btn-danger {
            background: #ef4444;
            color: white;
        }
        
        .btn:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }
        
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 1rem;
            margin: 2rem 0;
        }
        
        .stat-card {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 8px;
            padding: 1rem;
        }
        
        .stat-label {
            color: #94a3b8;
            font-size: 0.75rem;
        }
        
        .stat-value {
            font-size: 1.5rem;
            font-weight: 700;
            margin-top: 0.5rem;
        }
        
        .card-actions {
            display: flex;
            gap: 1rem;
            justify-content: center;
        }
        
        .card-list {
            margin-top: 2rem;
        }
        
        table {
            width: 100%;
            border-collapse: collapse;
        }
        
        th, td {
            padding: 0.75rem 1rem;
            text-align: left;
            border-bottom: 1px solid #334155;
        }
        
        th {
            color: #94a3b8;
            font-weight: 500;
        }
        
        .status-active {
            color: #22c55e;
        }
        
        .status-used {
            color: #ef4444;
        }
        
        .status-expired {
            color: #f59e0b;
        }
        
        /* 弹窗样式 */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0, 0, 0, 0.5);
            justify-content: center;
            align-items: center;
            z-index: 1000;
        }
        
        .modal.show {
            display: flex;
        }
        
        .modal-content {
            background: #1e293b;
            border-radius: 12px;
            padding: 2rem;
            max-width: 500px;
            width: 90%;
        }
        
        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1.5rem;
        }
        
        .modal-close {
            background: none;
            border: none;
            color: #94a3b8;
            font-size: 1.5rem;
            cursor: pointer;
        }
        
        .toast {
            position: fixed;
            bottom: 1rem;
            right: 1rem;
            padding: 0.75rem 1rem;
            border-radius: 8px;
            color: white;
            font-size: 0.875rem;
            animation: slideIn 0.3s ease;
            z-index: 1001;
        }
        
        .toast.success {
            background: #22c55e;
        }
        
        .toast.error {
            background: #ef4444;
        }
        
        .toast.warning {
            background: #f59e0b;
        }
        
        @keyframes slideIn {
            from {
                transform: translateY(100%);
                opacity: 0;
            }
            to {
                transform: translateY(0);
                opacity: 1;
            }
        }
        
        /* 加载动画 */
        .loader {
            width: 20px;
            height: 20px;
            border: 2px solid #f3f3f3;
            border-top: 2px solid #3b82f6;
            border-radius: 50%;
            animation: spin 1s linear infinite;
        }
        
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
        
        .loading {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 0.5rem;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="card">
            <h1>🎫 卡密验证管理系统</h1>
            
            <div class="card-form">
                <div class="form-group">
                    <label>Github Personal Access Token</label>
                    <input type="text" class="input" id="githubToken" 
                           placeholder="输入你的Github Personal Access Token"
                           data-lpignore="true">
                </div>
                
                <div class="form-group">
                    <label>仓库名称 (owner/repo)</label>
                    <input type="text" class="input" id="repoName" 
                           placeholder="例如: username/my-card-repo"
                           data-lpignore="true">
                </div>
                
                <div class="form-group">
                    <label>Issues标签 (用于分类)</label>
                    <input type="text" class="input" id="issueLabel" 
                           placeholder="例如: card-keys"
                           data-lpignore="true">
                </div>
                
                <div class="card-actions">
                    <button class="btn btn-primary" onclick="testConnection()" id="testBtn">
                        测试连接
                    </button>
                    <button class="btn btn-success" onclick="saveConfig()" id="saveBtn">
                        保存配置
                    </button>
                </div>
            </div>
            
            <div class="stats-grid" id="statsContainer" style="display: none;">
                <div class="stat-card">
                    <div class="stat-label">卡密总数</div>
                    <div class="stat-value" id="totalCards">0</div>
                </div>
                <div class="stat-card">
                    <div class="stat-label">可用卡密</div>
                    <div class="stat-value" id="availableCards">0</div>
                </div>
                <div class="stat-card">
                    <div class="stat-label">已使用</div>
                    <div class="stat-value" id="usedCards">0</div>
                </div>
            </div>
            
            <div class="card-list" id="cardListSection" style="display: none;">
                <h3 style="margin-bottom: 1rem;">卡密列表</h3>
                <div style="margin-bottom: 1rem; display: flex; gap: 1rem; align-items: center;">
                    <input type="text" class="input" id="searchKey" placeholder="搜索卡密" style="flex: 1;">
                    <button class="btn btn-primary" onclick="refreshCards()">刷新</button>
                    <button class="btn btn-success" onclick="showGenerateModal()">生成卡密</button>
                </div>
                
                <table id="cardTable">
                    <thead>
                        <tr>
                            <th>卡密</th>
                            <th>类型</th>
                            <th>天数</th>
                            <th>状态</th>
                            <th>创建时间</th>
                            <th>使用时间</th>
                            <th>操作</th>
                        </tr>
                    </thead>
                    <tbody id="cardTableBody">
                        <!-- 卡密列表会动态加载到这里 -->
                    </tbody>
                </table>
            </div>
            
            <!-- 测试卡密验证 -->
            <div style="margin-top: 2rem; padding-top: 2rem; border-top: 1px solid #334155;">
                <h3>卡密验证测试</h3>
                <div style="display: flex; gap: 1rem; align-items: center; margin-top: 1rem;">
                    <input type="text" class="input" id="testCardKey" 
                           placeholder="输入要测试的卡密"
                           style="flex: 1;">
                    <button class="btn btn-primary" onclick="testCard()">验证卡密</button>
                </div>
            </div>
        </div>
    </div>
    
    <!-- 生成卡密弹窗 -->
    <div class="modal" id="generateModal">
        <div class="modal-content">
            <div class="modal-header">
                <h3>生成卡密</h3>
                <button class="modal-close" onclick="closeGenerateModal()">×</button>
            </div>
            <div class="form-group">
                <label>卡密类型</label>
                <select class="input" id="cardType">
                    <option value="day">按天卡</option>
                    <option value="month">按月卡</option>
                    <option value="year">年卡</option>
                    <option value="permanent">永久卡</option>
                </select>
            </div>
            
            <div class="form-group">
                <label>有效期（天/月/年）</label>
                <input type="number" class="input" id="cardDays" value="30" min="1">
            </div>
            
            <div class="form-group">
                <label>生成数量</label>
                <input type="number" class="input" id="cardCount" value="1" min="1" max="100">
            </div>
            
            <div class="form-group">
                <label>备注（可选）</label>
                <textarea class="input" id="cardNote" rows="3" placeholder="卡密备注信息"></textarea>
            </div>
            
            <div style="margin-top: 1.5rem; display: flex; justify-content: flex-end; gap: 1rem;">
                <button class="btn" onclick="closeGenerateModal()">取消</button>
                <button class="btn btn-success" onclick="generateCards()">生成</button>
            </div>
        </div>
    </div>
    
    <!-- Toast 容器 -->
    <div id="toastContainer"></div>
    
    <script>
        // 配置存储
        let config = {
            githubToken: '',
            repoName: '',
            issueLabel: 'card-keys',
            isConnected: false
        };
        
        // 初始化
        function init() {
            loadConfig();
            if (config.githubToken && config.repoName) {
                showToast('正在连接到Github...', 'success');
                setTimeout(() => {
                    loadCards();
                }, 1000);
            }
        }
        
        // 加载配置
        function loadConfig() {
            const saved = localStorage.getItem('cardConfig');
            if (saved) {
                config = JSON.parse(saved);
                document.getElementById('githubToken').value = config.githubToken || '';
                document.getElementById('repoName').value = config.repoName || '';
                document.getElementById('issueLabel').value = config.issueLabel || 'card-keys';
            }
        }
        
        // 保存配置
        function saveConfig() {
            config.githubToken = document.getElementById('githubToken').value.trim();
            config.repoName = document.getElementById('repoName').value.trim();
            config.issueLabel = document.getElementById('issueLabel').value.trim() || 'card-keys';
            
            if (!config.githubToken || !config.repoName) {
                showToast('请填写完整的配置信息', 'error');
                return;
            }
            
            localStorage.setItem('cardConfig', JSON.stringify(config));
            showToast('配置保存成功', 'success');
            
            // 测试连接
            testConnection();
        }
        
        // 测试Github连接
        async function testConnection() {
            if (!config.githubToken || !config.repoName) {
                showToast('请先填写配置信息', 'error');
                return;
            }
            
            const testBtn = document.getElementById('testBtn');
            const originalText = testBtn.innerHTML;
            testBtn.innerHTML = '<div class="loader"></div>';
            testBtn.disabled = true;
            
            try {
                const response = await fetch(`https://api.github.com/repos/${config.repoName}/issues?labels=${config.issueLabel}&per_page=1`, {
                    headers: {
                        'Authorization': `token ${config.githubToken}`,
                        'Accept': 'application/vnd.github.v3+json'
                    }
                });
                
                if (response.ok) {
                    config.isConnected = true;
                    showToast('连接成功！', 'success');
                    
                    // 显示统计和卡密列表
                    document.getElementById('statsContainer').style.display = 'grid';
                    document.getElementById('cardListSection').style.display = 'block';
                    
                    loadCards();
                } else {
                    showToast(`连接失败: ${response.status}`, 'error');
                }
            } catch (error) {
                showToast('连接失败: ' + error.message, 'error');
            } finally {
                testBtn.innerHTML = originalText;
                testBtn.disabled = false;
            }
        }
        
        // 加载卡密列表
        async function loadCards() {
            if (!config.isConnected) return;
            
            try {
                const response = await fetch(`https://api.github.com/repos/${config.repoName}/issues?labels=${config.issueLabel}&per_page=100`, {
                    headers: {
                        'Authorization': `token ${config.githubToken}`,
                        'Accept': 'application/vnd.github.v3+json'
                    }
                });
                
                if (response.ok) {
                    const issues = await response.json();
                    displayCards(issues);
                    updateStats(issues);
                }
            } catch (error) {
                console.error('加载卡密失败:', error);
            }
        }
        
        // 显示卡密列表
        function displayCards(issues) {
            const tbody = document.getElementById('cardTableBody');
            tbody.innerHTML = '';
            
            const searchKey = document.getElementById('searchKey').value.toLowerCase();
            
            issues.forEach(issue => {
                const cardData = parseIssue(issue);
                if (!cardData) return;
                
                // 搜索过滤
                if (searchKey && !cardData.key.toLowerCase().includes(searchKey)) {
                    return;
                }
                
                const row = document.createElement('tr');
                
                // 计算状态
                const now = new Date();
                const isUsed = cardData.used;
                const isExpired = cardData.expireDate && new Date(cardData.expireDate) < now;
                
                let statusText = '可用';
                let statusClass = 'status-active';
                
                if (isUsed) {
                    statusText = '已使用';
                    statusClass = 'status-used';
                } else if (isExpired) {
                    statusText = '已过期';
                    statusClass = 'status-expired';
                }
                
                row.innerHTML = `
                    <td><code>${cardData.key}</code></td>
                    <td>${cardData.type || '按天卡'}</td>
                    <td>${cardData.days || '∞'}</td>
                    <td class="${statusClass}">${statusText}</td>
                    <td>${formatDate(cardData.createTime)}</td>
                    <td>${cardData.useTime ? formatDate(cardData.useTime) : '-'}</td>
                    <td>
                        <button class="btn" onclick="deleteCard(${issue.number})" style="font-size: 0.75rem; padding: 0.25rem 0.5rem;">删除</button>
                    </td>
                `;
                
                tbody.appendChild(row);
            });
        }
        
        // 更新统计信息
        function updateStats(issues) {
            const now = new Date();
            let total = 0;
            let available = 0;
            let used = 0;
            
            issues.forEach(issue => {
                const cardData = parseIssue(issue);
                if (!cardData) return;
                
                total++;
                const isUsed = cardData.used;
                const isExpired = cardData.expireDate && new Date(cardData.expireDate) < now;
                
                if (isUsed) {
                    used++;
                } else if (!isExpired) {
                    available++;
                }
            });
            
            document.getElementById('totalCards').textContent = total;
            document.getElementById('availableCards').textContent = available;
            document.getElementById('usedCards').textContent = used;
        }
        
        // 解析issue为卡密数据
        function parseIssue(issue) {
            try {
                const lines = issue.body.split('\n');
                const cardData = {};
                
                lines.forEach(line => {
                    if (line.includes(':')) {
                        const [key, value] = line.split(':').map(s => s.trim());
                        cardData[key] = value;
                    }
                });
                
                if (!cardData.key) return null;
                
                return {
                    ...cardData,
                    createTime: cardData.createTime ? new Date(cardData.createTime) : new Date(issue.created_at),
                    useTime: cardData.useTime ? new Date(cardData.useTime) : null,
                    expireDate: cardData.expireDate ? new Date(cardData.expireDate) : null,
                    used: cardData.used === 'true',
                    issueNumber: issue.number
                };
            } catch (error) {
                return null;
            }
        }
        
        // 生成卡密
        function showGenerateModal() {
            document.getElementById('generateModal').classList.add('show');
        }
        
        function cl
