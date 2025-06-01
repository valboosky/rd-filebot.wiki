# Troubleshooting

## Can't Build Containers

Check that your `.env` file is present and not ignored:
```bash
ls -la .env
```

## Reset Database Only

```bash
docker compose down -v
docker compose up -d
```

## FileBot License Expired

Upload a new `.psm` license via the admin panel.
