# FraudWatch-Bank-Transaction-Monitoring
FraudWatch is a MERN-based bank transaction monitoring platform that detects suspicious activities using rule-based fraud detection and provides fraud alerts, investigation management, and transaction analytics through a centralized dashboard.
FraudWatch – Bank Transaction Monitoring & Investigation Platform
FraudWatch is a full-stack MERN application designed to monitor bank transactions, identify suspicious activities using predefined rules, and manage fraud alerts and investigations through a centralized dashboard.
Features
- Dashboard: View transaction statistics, activity charts, and recent fraud alerts.
- Customer Management: Add, view, update, and manage customer records.
- Transaction Management: Create, monitor, and manage bank transactions.
- CSV Import: Upload transaction data, validate records, and identify duplicates.
- Fraud Detection: Identify suspicious transactions using rule-based detection.
- Fraud Alerts: Generate and manage alerts with different severity levels.
- Investigations: Review suspicious transactions, add notes, and record investigation decisions.
- Dataset Management: Switch between the default demo dataset and imported datasets.
- Analytics & Reports: Analyze transaction trends and fraud statistics.
Technology Stack
- Frontend: React.js, Vite
- Backend: Node.js, Express.js
- Database: MongoDB, Mongoose
- File Upload: Multer, CSV Parser
- API: REST APIs
Fraud Detection Rules
FraudWatch uses predefined rules to identify potentially suspicious activities:
1. High-value transactions exceeding a configured threshold.
2. Multiple transactions within a short time period.
3. Repeated failed transaction attempts.
4. Unusual transaction locations based on available customer history.
Suspicious transactions generate alerts for further investigation and are not automatically considered confirmed fraud.
