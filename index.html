<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Salary Divider</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .container {
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
            max-width: 600px;
            width: 100%;
            padding: 40px;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
            font-size: 28px;
        }

        .subtitle {
            color: #666;
            margin-bottom: 30px;
            font-size: 14px;
        }

        .input-group {
            margin-bottom: 30px;
        }

        label {
            display: block;
            margin-bottom: 8px;
            color: #555;
            font-weight: 600;
            font-size: 14px;
        }

        input[type="number"] {
            width: 100%;
            padding: 12px;
            border: 2px solid #e0e0e0;
            border-radius: 8px;
            font-size: 16px;
            transition: border-color 0.3s;
        }

        input[type="number"]:focus {
            outline: none;
            border-color: #667eea;
        }

        .categories {
            margin-bottom: 30px;
        }

        .category {
            background: #f8f9fa;
            padding: 15px;
            border-radius: 10px;
            margin-bottom: 15px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .category-info {
            flex: 1;
        }

        .category-name {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-bottom: 8px;
        }

        .category-name input[type="text"] {
            flex: 1;
            padding: 8px;
            border: 1px solid #ddd;
            border-radius: 6px;
            font-size: 14px;
        }

        .category-inputs {
            display: flex;
            gap: 10px;
            align-items: center;
        }

        .category-inputs input[type="number"] {
            width: 100px;
            padding: 6px;
            border: 1px solid #ddd;
            border-radius: 6px;
            font-size: 14px;
        }

        .category-label {
            font-size: 12px;
            color: #666;
        }

        .category-display {
            display: flex;
            flex-direction: column;
            align-items: flex-end;
            margin-left: 20px;
        }

        .category-amount {
            font-size: 20px;
            font-weight: bold;
            color: #667eea;
        }

        .category-percent {
            font-size: 12px;
            color: #888;
        }

        .remove-btn {
            background: #ff4757;
            color: white;
            border: none;
            padding: 8px 12px;
            border-radius: 6px;
            cursor: pointer;
            font-size: 14px;
            transition: background 0.3s;
        }

        .remove-btn:hover {
            background: #ee5a6f;
        }

        .add-btn {
            background: #667eea;
            color: white;
            border: none;
            padding: 12px 24px;
            border-radius: 8px;
            cursor: pointer;
            font-size: 14px;
            font-weight: 600;
            width: 100%;
            transition: background 0.3s;
        }

        .add-btn:hover {
            background: #5568d3;
        }

        .total-section {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 20px;
            border-radius: 10px;
            text-align: center;
        }

        .total-label {
            font-size: 14px;
            opacity: 0.9;
            margin-bottom: 5px;
        }

        .total-amount {
            font-size: 32px;
            font-weight: bold;
        }

        .warning {
            background: #fff3cd;
            color: #856404;
            padding: 10px;
            border-radius: 6px;
            margin-top: 15px;
            font-size: 14px;
            text-align: center;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>💰 Salary Divider</h1>
        <p class="subtitle">Divide your salary into different categories</p>

        <div class="input-group">
            <label for="salary">Incoming Salary</label>
            <input type="number" id="salary" placeholder="Enter your salary" value="50000" min="0" step="0.01">
        </div>

        <div class="categories" id="categories"></div>

        <button class="add-btn" onclick="addCategory()">+ Add Category</button>

        <div class="total-section" style="margin-top: 30px;">
            <div class="total-label">Total Allocated</div>
            <div class="total-amount" id="totalPercentage">0%</div>
        </div>

        <div id="warning" class="warning" style="display: none;">
            Warning: Total percentage exceeds 100%
        </div>
    </div>

    <script>
        let categories = [
            { name: 'Savings', amount: 10000 }
        ];

        function renderCategories() {
            const container = document.getElementById('categories');
            const salary = parseFloat(document.getElementById('salary').value) || 0;
            
            container.innerHTML = categories.map((cat, index) => {
                const percentage = salary > 0 ? (cat.amount / salary * 100) : 0;
                return `
                <div class="category">
                    <div class="category-info">
                        <div class="category-name">
                            <input type="text" value="${cat.name}" onchange="updateCategoryName(${index}, this.value)" placeholder="Category name">
                        </div>
                        <div class="category-inputs">
                            <div>
                                <div class="category-label">Amount</div>
                                <input type="number" value="${cat.amount}" onchange="updateCategoryAmount(${index}, this.value)" min="0" step="0.01">
                            </div>
                            <div>
                                <div class="category-label">Percentage</div>
                                <input type="number" value="${percentage.toFixed(1)}" onchange="updateCategoryPercentage(${index}, this.value)" min="0" max="100" step="0.1">
                            </div>
                        </div>
                    </div>
                    <div class="category-display">
                        <div class="category-amount">₱${cat.amount.toFixed(2)}</div>
                        <div class="category-percent">${percentage.toFixed(1)}%</div>
                    </div>
                    <button class="remove-btn" onclick="removeCategory(${index})">✕</button>
                </div>
            `;
            }).join('');

            updateTotal();
        }

        function updateCategoryName(index, name) {
            categories[index].name = name;
        }

        function updateCategoryAmount(index, amount) {
            categories[index].amount = parseFloat(amount) || 0;
            renderCategories();
        }

        function updateCategoryPercentage(index, percentage) {
            const salary = parseFloat(document.getElementById('salary').value) || 0;
            categories[index].amount = (salary * parseFloat(percentage)) / 100;
            renderCategories();
        }

        function addCategory() {
            categories.push({ name: 'New Category', amount: 0 });
            renderCategories();
        }

        function removeCategory(index) {
            categories.splice(index, 1);
            renderCategories();
        }

        function updateTotal() {
            const salary = parseFloat(document.getElementById('salary').value) || 0;
            const totalAmount = categories.reduce((sum, cat) => sum + cat.amount, 0);
            const totalPercentage = salary > 0 ? (totalAmount / salary * 100) : 0;
            
            document.getElementById('totalPercentage').innerHTML = `₱${totalAmount.toFixed(2)}<br><span style="font-size: 18px;">${totalPercentage.toFixed(1)}%</span>`;
            
            const warning = document.getElementById('warning');
            if (totalAmount > salary) {
                warning.style.display = 'block';
                warning.textContent = `Warning: Total allocated (₱${totalAmount.toFixed(2)}) exceeds salary (₱${salary.toFixed(2)})`;
            } else {
                warning.style.display = 'none';
            }
        }

        document.getElementById('salary').addEventListener('input', renderCategories);

        renderCategories();
    </script>
</body>
</html>