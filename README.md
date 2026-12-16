# Inventory Management System (IMS): Python + JSON

A basic **inventory management system** that uses JSON files as a simple NoSQL store. Built as an internship task at **Elite Techno Group (ETG)**.

## What it does

- **Add items** to the inventory (product ID, name, quantity, price)
- **Sell / purchase items** for a customer, which **updates stock** automatically
- **Generate a bill** for each purchase
- Keep a **sales record** of every transaction

## Files

| File | Purpose |
|---|---|
| `IMS_ETG_Project1/Adding_items.ipynb` | Add new products to the inventory |
| `IMS_ETG_Project1/Purchase_items.ipynb` | Customer purchase: check stock, generate a bill, update inventory |
| `IMS_ETG_Project1/Project.ipynb` | Main project notebook |
| `IMS_ETG_Project1/records.json` | Inventory data (the "database") |
| `IMS_ETG_Project1/sale.json` | Sales records |

## Tech stack

Python · Jupyter Notebook · JSON (file-based NoSQL storage)

## Run it

```bash
git clone https://github.com/lalitasavale/Inventory-Management-System-IMS-.git
cd Inventory-Management-System-IMS-/IMS_ETG_Project1
pip install jupyter
jupyter notebook
```

Open `Adding_items.ipynb` to add stock, then `Purchase_items.ipynb` to make a sale.

## Author

Lalita Sawle · [LinkedIn](https://www.linkedin.com/in/lalita-sawle-245791218)
