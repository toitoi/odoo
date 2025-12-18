## First time setup

python -m venv ./virtual/environment
.\virtual\environment\Scripts\Activate.ps1
pip install setuptools wheel
pip install -r requirements.txt

docker run --name odoo-postgres -d -p 5432:5432 -e POSTGRES_PASSWORD=password -d postgres

python odoo-bin -r odoo -w odoo --addons-path=D:\ws\enterprise,addons -d odoo

http://localhost:8069

## Development

.\virtual\environment\Scripts\Activate.ps1
python odoo-bin -r odoo -w odoo --addons-path=D:\ws\enterprise,addons -d odoo
http://localhost:8069


### Add new field to db, 
in enterprise module addon folder, l10n_my_hr_payroll
edit models, hr_employee.py, add a new fields,
run below with extra "-u l10n_my_hr_payroll" to trigger a module update to insert new column into hr_employee table.
```shell
python odoo-bin -r odoo -w odoo --addons-path=D:\ws\enterprise,addons -d odoo -u l10n_my_hr_payroll
```
