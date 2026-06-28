<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HS Maintenance Portal - Office Dashboard</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap');

        body {
            font-family: 'Inter', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 50%, #f093fb 100%);
            min-height: 100vh;
            padding: 20px;
            position: relative;
            overflow-x: hidden;
        }

        /* Animated background */
        body::before {
            content: '';
            position: fixed;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.1) 1px, transparent 1px);
            background-size: 50px 50px;
            animation: moveBackground 20s linear infinite;
            z-index: -1;
            pointer-events: none;
        }

        @keyframes moveBackground {
            0% { transform: translate(0, 0); }
            100% { transform: translate(50px, 50px); }
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            position: relative;
            z-index: 1;
        }

        /* Glass effect helper */
        .glass {
            background: rgba(255, 255, 255, 0.15);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border: 1px solid rgba(255, 255, 255, 0.25);
            border-radius: 20px;
            box-shadow: 0 8px 32px 0 rgba(31, 38, 135, 0.15);
            transition: all 0.3s ease;
        }

        .glass:hover {
            background: rgba(255, 255, 255, 0.2);
            border-color: rgba(255, 255, 255, 0.35);
            box-shadow: 0 12px 40px 0 rgba(31, 38, 135, 0.25);
            transform: translateY(-4px);
        }

        /* Header */
        .header {
            padding: 40px 30px;
            margin-bottom: 40px;
            position: relative;
            overflow: hidden;
        }

        .header::before {
            content: '';
            position: absolute;
            top: -50%;
            right: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.1) 0%, transparent 70%);
            animation: float 15s ease-in-out infinite;
            pointer-events: none;
        }

        @keyframes float {
            0%, 100% { transform: translate(0, 0) scale(1); }
            50% { transform: translate(30px, -30px) scale(1.1); }
        }

        .header-content {
            display: flex;
            align-items: center;
            gap: 25px;
            position: relative;
            z-index: 2;
        }

        .logo {
            width: 80px;
            height: 80px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            border-radius: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: 700;
            font-size: 32px;
            box-shadow: 0 8px 32px 0 rgba(102, 126, 234, 0.3);
            backdrop-filter: blur(10px);
        }

        .header-text h1 {
            color: white;
            font-size: 36px;
            font-weight: 700;
            margin: 0;
            line-height: 1.2;
            text-shadow: 0 2px 10px rgba(0, 0, 0, 0.2);
        }

        .header-text p {
            color: rgba(255, 255, 255, 0.9);
            font-weight: 500;
            margin: 8px 0 0 0;
            font-size: 16px;
            text-shadow: 0 1px 5px rgba(0, 0, 0, 0.1);
        }

        /* Alert Styles */
        .alert {
            padding: 16px 20px;
            border-radius: 16px;
            margin-bottom: 20px;
            display: none;
            animation: slideDown 0.4s ease-out;
            font-weight: 500;
            backdrop-filter: blur(20px);
            border: 1px solid rgba(255, 255, 255, 0.25);
            box-shadow: 0 8px 32px 0 rgba(31, 38, 135, 0.15);
        }

        @keyframes slideDown {
            from {
                opacity: 0;
                transform: translateY(-20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .alert-success {
            background: rgba(16, 185, 129, 0.15);
            color: #10b981;
            border-color: rgba(16, 185, 129, 0.3);
        }

        .alert-error {
            background: rgba(239, 68, 68, 0.15);
            color: #ef4444;
            border-color: rgba(239, 68, 68, 0.3);
        }

        .alert-warning {
            background: rgba(245, 158, 11, 0.15);
            color: #f59e0b;
            border-color: rgba(245, 158, 11, 0.3);
        }

        /* Info Box */
        .info-box {
            background: rgba(147, 112, 219, 0.15);
            border-left: 4px solid rgba(147, 112, 219, 0.5);
            padding: 18px 20px;
            border-radius: 16px;
            margin-bottom: 24px;
            font-size: 14px;
            color: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(10px);
            border-top: 1px solid rgba(255, 255, 255, 0.15);
        }

        .info-box strong {
            color: white;
            display: block;
            margin-bottom: 6px;
            font-weight: 600;
        }

        /* Card Grid */
        .main-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 24px;
            margin-bottom: 30px;
        }

        @media (max-width: 768px) {
            .main-content {
                grid-template-columns: 1fr;
            }
        }

        .card {
            padding: 30px;
            position: relative;
            overflow: hidden;
        }

        .card::before {
            content: '';
            position: absolute;
            top: -50%;
            right: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.05) 0%, transparent 70%);
            pointer-events: none;
        }

        .card-content {
            position: relative;
            z-index: 2;
        }

        .card h2 {
            color: white;
            font-size: 18px;
            margin-bottom: 24px;
            font-weight: 600;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .card h2 span {
            font-size: 24px;
        }

        .form-group {
            margin-bottom: 18px;
        }

        label {
            display: block;
            color: rgba(255, 255, 255, 0.95);
            font-weight: 500;
            margin-bottom: 10px;
            font-size: 14px;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        input, select {
            width: 100%;
            padding: 14px 16px;
            border: 1px solid rgba(255, 255, 255, 0.2);
            border-radius: 12px;
            font-size: 14px;
            font-family: inherit;
            transition: all 0.3s ease;
            background: rgba(255, 255, 255, 0.08);
            color: white;
            backdrop-filter: blur(10px);
        }

        input::placeholder {
            color: rgba(255, 255, 255, 0.5);
        }

        input:focus, select:focus {
            outline: none;
            border-color: rgba(255, 255, 255, 0.4);
            background: rgba(255, 255, 255, 0.12);
            box-shadow: 0 0 0 3px rgba(147, 112, 219, 0.2);
        }

        select {
            appearance: none;
            -webkit-appearance: none;
            -moz-appearance: none;
            background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 12 12'%3E%3Cpath fill='%23ffffff' d='M6 9L1 4h10z'/%3E%3C/svg%3E");
            background-repeat: no-repeat;
            background-position: right 14px center;
            background-color: rgba(255, 255, 255, 0.08);
            padding-right: 40px;
        }

        select option {
            background: #667eea;
            color: white;
            padding: 10px;
        }

        select option:hover {
            background: #764ba2;
        }

        /* Buttons */
        .button-group {
            display: flex;
            gap: 12px;
            flex-wrap: wrap;
            margin-top: 24px;
        }

        button {
            flex: 1;
            min-width: 130px;
            padding: 14px 20px;
            border: none;
            border-radius: 12px;
            font-size: 14px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            text-transform: uppercase;
            letter-spacing: 0.5px;
            position: relative;
            overflow: hidden;
        }

        button::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: rgba(255, 255, 255, 0.2);
            transition: left 0.3s ease;
            z-index: 0;
        }

        button:hover::before {
            left: 100%;
        }

        button > * {
            position: relative;
            z-index: 1;
        }

        .btn-primary {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            box-shadow: 0 8px 24px 0 rgba(102, 126, 234, 0.3);
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 12px 32px 0 rgba(102, 126, 234, 0.4);
        }

        .btn-primary:active {
            transform: translateY(0);
        }

        .btn-success {
            background: linear-gradient(135deg, #10b981 0%, #059669 100%);
            color: white;
            box-shadow: 0 8px 24px 0 rgba(16, 185, 129, 0.3);
        }

        .btn-success:hover {
            transform: translateY(-2px);
            box-shadow: 0 12px 32px 0 rgba(16, 185, 129, 0.4);
        }

        .spinner {
            display: none;
            width: 16px;
            height: 16px;
            border: 2px solid rgba(255, 255, 255, 0.3);
            border-top-color: white;
            border-radius: 50%;
            animation: spin 0.8s linear infinite;
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }

        /* Quick Actions */
        .quick-actions {
            padding: 30px;
            margin-bottom: 24px;
        }

        .quick-actions h2 {
            color: white;
            font-size: 18px;
            margin-bottom: 20px;
            font-weight: 600;
        }

        .quick-action-item {
            padding: 14px 16px;
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 12px;
            margin-bottom: 12px;
            font-size: 13px;
            color: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(10px);
            transition: all 0.3s ease;
        }

        .quick-action-item:hover {
            background: rgba(255, 255, 255, 0.08);
            border-color: rgba(255, 255, 255, 0.2);
        }

        .quick-action-item code {
            background: rgba(0, 0, 0, 0.2);
            padding: 3px 8px;
            border-radius: 4px;
            font-family: 'Courier New', monospace;
            color: #a78bfa;
            margin: 0 4px;
        }

        /* Footer */
        .footer {
            text-align: center;
            color: rgba(255, 255, 255, 0.8);
            margin-top: 40px;
            font-size: 12px;
            text-shadow: 0 1px 3px rgba(0, 0, 0, 0.2);
        }

        .footer p {
            margin: 6px 0;
            font-weight: 500;
        }

        .close-btn {
            background: none;
            border: none;
            color: rgba(255, 255, 255, 0.7);
            font-size: 24px;
            cursor: pointer;
            padding: 0;
            width: 32px;
            height: 32px;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.3s ease;
            flex-shrink: 0;
        }

        .close-btn:hover {
            color: white;
            transform: rotate(90deg);
        }

        /* Responsive */
        @media (max-width: 600px) {
            .header-content {
                flex-direction: column;
                text-align: center;
            }

            .header-text h1 {
                font-size: 24px;
            }

            .header-text p {
                font-size: 14px;
            }

            .card {
                padding: 20px;
            }

            button {
                min-width: 100%;
            }
        }

        /* Loading state */
        button:disabled {
            opacity: 0.7;
            cursor: not-allowed;
        }

        /* Success animation */
        @keyframes successPulse {
            0% { box-shadow: 0 0 0 0 rgba(16, 185, 129, 0.4); }
            70% { box-shadow: 0 0 0 10px rgba(16, 185, 129, 0); }
            100% { box-shadow: 0 0 0 0 rgba(16, 185, 129, 0); }
        }

        .alert.pulse {
            animation: successPulse 0.5s ease-out;
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- Header -->
        <div class="header glass">
            <div class="header-content">
                <div class="logo">HS</div>
                <div class="header-text">
                    <h1>Acer Maintenance</h1>
                    <p>Office Management Dashboard</p>
                </div>
            </div>
        </div>

        <!-- Alerts -->
        <div id="successAlert" class="alert alert-success">
            <strong>✓ Success!</strong> <span id="successMessage"></span>
        </div>
        <div id="errorAlert" class="alert alert-error">
            <strong>✗ Error!</strong> <span id="errorMessage"></span>
        </div>
        <div id="warningAlert" class="alert alert-warning">
            <strong>⚠ Note:</strong> <span id="warningMessage"></span>
        </div>

        <!-- Info Box -->
        <div class="info-box glass" id="quickTipBox">
            <div style="display: flex; justify-content: space-between; align-items: flex-start;">
                <div>
                    <strong>💡 Quick Tip</strong>
                    Select a ticket, choose an action, and watch your Google Sheet update in real-time!
                </div>
                <button class="close-btn" onclick="closeBox('quickTipBox')">✕</button>
            </div>
        </div>

        <!-- Quick Actions Reference -->
        <div class="quick-actions glass" id="quickActionsBox">
            <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px;">
                <h2 style="margin: 0;">What you can do</h2>
                <button class="close-btn" onclick="closeBox('quickActionsBox')">✕</button>
            </div>
            <div class="quick-action-item">
                <strong>📝 Update Status:</strong> Change any ticket's status (Pending, In Progress, Completed, etc.)
            </div>
            <div class="quick-action-item">
                <strong>✅ Mark Completed:</strong> Mark work as done and auto-record the completion date
            </div>
            <div class="quick-action-item">
                <strong>👷 Assign Technician:</strong> Add technician details (name, phone, trade)
            </div>
            <div class="quick-action-item">
                <strong>💰 Update Billing:</strong> Set billing status and amount for chargeable work
            </div>
        </div>

        <!-- Main Forms -->
        <div class="main-content">
            <!-- Card 1: Update Status -->
            <div class="card glass">
                <div class="card-content">
                    <h2><span>📝</span> Update Status</h2>
                    <div class="form-group">
                        <label for="ticketNumber1">Ticket Number</label>
                        <input type="text" id="ticketNumber1" placeholder="HS-MNT-00001" required>
                    </div>
                    <div class="form-group">
                        <label for="newStatus">New Status</label>
                        <select id="newStatus" required>
                            <option value="">Select Status</option>
                            <option value="New">New</option>
                            <option value="Pending">Pending</option>
                            <option value="Searching Technician">Searching Technician</option>
                            <option value="Technician Assigned">Technician Assigned</option>
                            <option value="Work Started">Work Started</option>
                            <option value="Waiting">Waiting</option>
                            <option value="In Progress">In Progress</option>
                            <option value="Completed">Completed</option>
                            <option value="Closed">Closed</option>
                        </select>
                    </div>
                    <div class="button-group">
                        <button class="btn-primary" onclick="updateStatus()">
                            <span class="spinner" id="spinner1"></span>
                            Update Status
                        </button>
                    </div>
                </div>
            </div>

            <!-- Card 2: Mark Completed -->
            <div class="card glass">
                <div class="card-content">
                    <h2><span>✅</span> Mark Completed</h2>
                    <div class="form-group">
                        <label for="ticketNumber2">Ticket Number</label>
                        <input type="text" id="ticketNumber2" placeholder="HS-MNT-00001" required>
                    </div>
                    <div class="info-box" style="background: rgba(147, 112, 219, 0.15); border: none; margin-bottom: 20px;">
                        Auto-records today's date as completion date
                    </div>
                    <div class="button-group">
                        <button class="btn-success" onclick="completeTicket()">
                            <span class="spinner" id="spinner2"></span>
                            Mark Completed
                        </button>
                    </div>
                </div>
            </div>

            <!-- Card 3: Assign Technician -->
            <div class="card glass">
                <div class="card-content">
                    <h2><span>👷</span> Assign Technician</h2>
                    <div class="form-group">
                        <label for="ticketNumber3">Ticket Number</label>
                        <input type="text" id="ticketNumber3" placeholder="HS-MNT-00001" required>
                    </div>
                    <div class="form-group">
                        <label for="techName">Technician Name</label>
                        <input type="text" id="techName" placeholder="Rahul Kumar" required>
                    </div>
                    <div class="form-group">
                        <label for="techPhone">Phone Number</label>
                        <input type="tel" id="techPhone" placeholder="9876543210" required>
                    </div>
                    <div class="form-group">
                        <label for="techTrade">Trade/Skill</label>
                        <select id="techTrade" required>
                            <option value="">Select Trade</option>
                            <option value="Electrician">Electrician</option>
                            <option value="Carpenter">Carpenter</option>
                            <option value="Fabricator">Fabricator</option>
                            <option value="Painter">Painter</option>
                            <option value="Installer">Installer</option>
                            <option value="Helper">Helper</option>
                        </select>
                    </div>
                    <div class="button-group">
                        <button class="btn-primary" onclick="assignTechnician()">
                            <span class="spinner" id="spinner3"></span>
                            Assign Technician
                        </button>
                    </div>
                </div>
            </div>

            <!-- Card 4: Update Billing -->
            <div class="card glass">
                <div class="card-content">
                    <h2><span>💰</span> Update Billing</h2>
                    <div class="form-group">
                        <label for="ticketNumber4">Ticket Number</label>
                        <input type="text" id="ticketNumber4" placeholder="HS-MNT-00001" required>
                    </div>
                    <div class="form-group">
                        <label for="billStatus">Bill Status</label>
                        <select id="billStatus" required>
                            <option value="">Select Status</option>
                            <option value="Paid">Paid</option>
                            <option value="Pending">Pending</option>
                            <option value="Not Applicable">Not Applicable</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label for="billAmount">Amount (₹)</label>
                        <input type="number" id="billAmount" placeholder="5000" min="0" required>
                    </div>
                    <div class="button-group">
                        <button class="btn-primary" onclick="updateBilling()">
                            <span class="spinner" id="spinner4"></span>
                            Update Billing
                        </button>
                    </div>
                </div>
            </div>
        </div>

        <!-- Footer -->
        <div class="footer">
            <p>Hindustan Signages | Acer Maintenance Portal</p>
            <p>Connected to Google Sheets • Real-time Updates • v1.0</p>
        </div>
    </div>

    <script>
        const ENDPOINT_URL = "https://script.google.com/macros/s/AKfycbwww02P40zVGGRnGhT5BYXYQkO3hGQv7SkyhjUBofTcK_UFYhB7WOSvyqjXbwHqVOyX/exec";
        const API_KEY = "hs_maint_prod_akjhd12345xyz";

        function showAlert(type, message) {
            const alertId = type === 'success' ? 'successAlert' : type === 'error' ? 'errorAlert' : 'warningAlert';
            const messageId = type === 'success' ? 'successMessage' : type === 'error' ? 'errorMessage' : 'warningMessage';
            
            document.getElementById(messageId).textContent = message;
            const alert = document.getElementById(alertId);
            alert.style.display = 'block';
            
            if (type === 'success') {
                alert.classList.add('pulse');
                setTimeout(() => alert.classList.remove('pulse'), 500);
            }
            
            setTimeout(() => {
                alert.style.display = 'none';
            }, 5000);
        }

        function showSpinner(spinnerNum, show) {
            const spinner = document.getElementById(`spinner${spinnerNum}`);
            spinner.style.display = show ? 'inline-block' : 'none';
        }

        async function callEndpoint(payload, spinnerNum) {
            showSpinner(spinnerNum, true);
            
            try {
                const response = await fetch(ENDPOINT_URL, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({ apiKey: API_KEY, ...payload })
                });

                const text = await response.text();
                if (!text) {
                    showAlert('error', 'No response. Please try again.');
                    showSpinner(spinnerNum, false);
                    return;
                }

                const result = JSON.parse(text);
                if (result.success) {
                    showAlert('success', result.message);
                    clearForms();
                } else {
                    showAlert('error', result.message || 'Something went wrong');
                }
                showSpinner(spinnerNum, false);
            } catch (error) {
                showAlert('error', 'Network error: ' + error.message);
                showSpinner(spinnerNum, false);
            }
        }

        function clearForms() {
            document.getElementById('ticketNumber1').value = '';
            document.getElementById('newStatus').value = '';
            document.getElementById('ticketNumber2').value = '';
            document.getElementById('ticketNumber3').value = '';
            document.getElementById('techName').value = '';
            document.getElementById('techPhone').value = '';
            document.getElementById('techTrade').value = '';
            document.getElementById('ticketNumber4').value = '';
            document.getElementById('billStatus').value = '';
            document.getElementById('billAmount').value = '';
        }

        function updateStatus() {
            const ticketNumber = document.getElementById('ticketNumber1').value.trim();
            const status = document.getElementById('newStatus').value;
            if (!ticketNumber || !status) {
                showAlert('warning', 'Please fill in all fields');
                return;
            }
            callEndpoint({
                action: 'updateTicketStatus',
                ticketNumber: ticketNumber,
                status: status,
                sheet: 'Maintenance Tickets'
            }, 1);
        }

        function completeTicket() {
            const ticketNumber = document.getElementById('ticketNumber2').value.trim();
            if (!ticketNumber) {
                showAlert('warning', 'Please enter ticket number');
                return;
            }
            callEndpoint({
                action: 'completeTicket',
                ticketNumber: ticketNumber,
                sheet: 'Maintenance Tickets'
            }, 2);
        }

        function assignTechnician() {
            const ticketNumber = document.getElementById('ticketNumber3').value.trim();
            const techName = document.getElementById('techName').value.trim();
            const techPhone = document.getElementById('techPhone').value.trim();
            const techTrade = document.getElementById('techTrade').value;
            if (!ticketNumber || !techName || !techPhone || !techTrade) {
                showAlert('warning', 'Please fill in all fields');
                return;
            }
            callEndpoint({
                action: 'assignTechnician',
                ticketNumber: ticketNumber,
                technicianName: techName,
                technicianNumber: techPhone,
                trade: techTrade,
                sheet: 'Maintenance Tickets'
            }, 3);
        }

        function updateBilling() {
            const ticketNumber = document.getElementById('ticketNumber4').value.trim();
            const billStatus = document.getElementById('billStatus').value;
            const billAmount = document.getElementById('billAmount').value;
            if (!ticketNumber || !billStatus || !billAmount) {
                showAlert('warning', 'Please fill in all fields');
                return;
            }
            callEndpoint({
                action: 'updateBilling',
                ticketNumber: ticketNumber,
                billStatus: billStatus,
                billAmount: parseFloat(billAmount),
                sheet: 'Maintenance Tickets'
            }, 4);
        }

        function closeBox(boxId) {
            const box = document.getElementById(boxId);
            box.style.animation = 'slideUp 0.3s ease-out forwards';
            setTimeout(() => {
                box.style.display = 'none';
            }, 300);
        }

        const style = document.createElement('style');
        style.textContent = `
            @keyframes slideUp {
                from {
                    opacity: 1;
                    transform: translateY(0);
                }
                to {
                    opacity: 0;
                    transform: translateY(-20px);
                }
            }
        `;
        document.head.appendChild(style);
    </script>
</body>
</html>
