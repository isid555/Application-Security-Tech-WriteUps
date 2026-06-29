1. Vulnerability: Business Logic — Negative-Quantity Cart 


2. Description - When we add items to the cart  ,  the quantity can be entered negative values also , which negatives the prices 
3. Steps to Reproduce - 
![alt text](<Screenshot 2026-06-29 122048.png>)

 ![alt text](<Screenshot 2026-06-29 122114.png>)

4. Impact - WHen the price becomes negative , negative *negative = positive , it helps the user to gain the amount instd of spending it
5. Remediation - He needs to keep a filtering logic , that always checks if the quantity is greater than equal to 0

6. CVSS Score - calculate using https://www.first.org/cvss/calculator/3.1

