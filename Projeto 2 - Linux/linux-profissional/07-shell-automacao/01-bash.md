# Bash

```bash
#!/bin/bash
set -euo pipefail

NOME="Henrique"
echo "Olá, $NOME"

if [ -f /etc/passwd ]; then
  echo "Arquivo encontrado"
fi
```

Executar:
```bash
chmod +x script.sh
./script.sh
```
