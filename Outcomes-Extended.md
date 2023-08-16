script #1

DJANGO_SETTINGS_MODULE=spotlight.settings.local_settings  python -m spotlight.scripts.data_management.add_daytime_increments_to_company_and_community -d local.wazoku.com -v '{"weeks_in_month": 4, "days_in_week": 5, "hours_in_day": 8, "days_in_month": 20}' -y


