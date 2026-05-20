# Project Name : DMoney Performance Testing

## Project Description :
A performance testing project for the Dmoney API using JMeter. This project simulates real-world financial transaction scenarios including deposits, money transfers, and payments — with full assertion coverage and dynamic data handling via CSV files and Random Variable Controllers.

### Technnology Used:
- Apache Jmeter
- Visual Studio Code

### How to run:
1. Open JMeter
2. Go to File → Open → select dmoney.jmx
3. Update CSV file paths if needed
4. Click the ▶️ Start button

### Test Scenarios:
1. Deposit (Agent → Customer)
   - 5 Agents each perform deposits for 10 Customers
   - Agent logs in once and reuses token across all threads
   - Transaction amount is randomized using Random Variable Controller
     
2.  Send Money (Customer → Customer)
    - 5 Customers each send money to 10 other Customers
    - Customer token is generated once and reused per thread
    - Uses small random amounts to prevent balance exhaustion
 
3. Payment (Customer → Merchant)
   - 5 Customers each make payments to 2 Merchants
   - Customer token is generated once and reused per thread
   - Dynamic amounts via Random Variable Controller

### CSV Data Files:
1. `deposit.csv` - Contains agent credentials and customer phone numbers for deposit transactions
2. `sendMoney.csv` - Contains sender customer credentials and receiver customer phone numbers for sendmoney transaction
3. `payment.csv` - Contains customer credentials and merchant phone numbers for payment transaction

### CLI Report:
<img width="2285" height="431" alt="image" src="https://github.com/user-attachments/assets/242ed1e6-961c-458f-97c0-3bfeecdb3e09" />
<img width="2274" height="443" alt="image" src="https://github.com/user-attachments/assets/362fbae6-490c-4a98-a185-bf4e04183e32" />


