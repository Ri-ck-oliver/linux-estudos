# Backup

```bash
tar -czf backup.tar.gz /home/usuario
tar -xzf backup.tar.gz
tar -tzf backup.tar.gz
rsync -avh /origem/ /destino/
```

Backup deve ser testado por restauração.
