# Arquivos, Diretórios e Links

## Busca
```bash
find /etc -name passwd
find /home -type f
locate passwd
grep -i linux arquivo.txt
grep -r root /etc
```

## Links
```bash
ln arquivo.txt copia.txt
ln -s arquivo.txt atalho.txt
ls -li
```

`ln` cria link físico; `ln -s` cria link simbólico.
