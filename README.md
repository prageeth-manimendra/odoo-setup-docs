# My Odoo Enterprise v19 Setup

## Structure
```
~/Development/odoo-enterprise/
├── odoo-community/          # Odoo Community Edition
├── odoo-enterprise/         # Odoo Enterprise modules
├── odoo.conf               # Configuration file
└── .gitignore
```

## Database
- Database: odoo_test1
- User: prageeth@nerosoftsolutions.com
- PostgreSQL user: odoo

## Starting Odoo
```bash
cd ~/Development/odoo-enterprise/odoo-community
source venv/bin/activate
./odoo-bin -c ../odoo.conf
```

## Access
- URL: http://localhost:8069
- Database: odoo_test1
