# Bank Account (OOP in Python)
![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Type](https://img.shields.io/badge/Type-CLI%20Project-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
<img src="https://img.shields.io/badge/Level-Intermediate-orange" alt="Intermediate">


A small project built while practising object-oriented programming in Python. It models a simple bank account where the balance is kept private and can only be changed through deposit and withdrawal methods.

## What it covers

- Creating a class with `__init__`
- Encapsulation using a private attribute (`__balance`)
- Input checks for deposits and withdrawals
- Guarding against overdrawing the account

## How it works

| Method | What it does |
|---|---|
| `deposit(amount)` | Adds money if the amount is greater than zero |
| `withdraw(amount)` | Deducts money if the amount is valid and the balance is enough |
| `show_balance()` | Prints the current balance |

The balance can't be edited directly from outside the class, so every change goes through a method that checks it first.

## Run it

```bash
python bank_account.py
```

## Example output

```
Deposit successful: 5,000
Withdrawal successful: 3,000
Current balance: 12,000
```

## What I'd add next

- Transaction history
- A savings account class that inherits from `BankAccount`
- A simple menu so the account can be used interactively

## 👤 Author

# **Rammal Ahmed**

**AI & Data Science Enthusiast** | **Microsoft Dynamics 365 CRM Developer** | **Power Platform** | **UI/UX Designer** | **Graphic Designer & Illustrator**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/rammal-ahmed-58184b325)
[![GitHub](https://img.shields.io/badge/GitHub-Rammal--Ahmed-181717?style=flat&logo=github)](https://github.com/Rammal-Ahmed)


<div align="center">
<p align="center">

  If you found this useful, consider giving it a star ⭐
  
  🌱 More projects and practical exercises coming soon
</p>

**✨ I truly value your feedback and welcome any suggestions for improvement 💬**

**💡 Always open to fresh perspectives, constructive feedback, and new ideas 🤝**


## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details



*Developed as part of my Python programming practice*


**Project Status:** Completed

</div>
Displaying Git Repo prompt.txt.
