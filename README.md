# Instalador do painel (versão 2.0, Linux)

Instalador criptografado, para a equipe de TI. Sem a senha, o arquivo não abre. A senha é entregue por outro canal, diretamente à TI.

## Baixar

Em **Releases**, baixe `instalador-2026.12.23.zip.gpg`. Ignore "Source code": não é o instalador.

## Conferir e abrir

No servidor Linux, na pasta onde está o arquivo:

```bash
echo "3d8438bd2fdcd5e613dba3108b52f0a1faf8325320c09d6906a55e6564db3cb1  instalador-2026.12.23.zip.gpg" | sha256sum -c
gpg --no-symkey-cache --pinentry-mode loopback -o instalador.zip -d instalador-2026.12.23.zip.gpg && python3 -m zipfile -e instalador.zip instalador
```

- O primeiro comando precisa mostrar `OK` (ou `SUCESSO`). Se não mostrar, baixe de novo.
- O segundo pede a senha, que não aparece ao digitar. Os hifens fazem parte dela.
- Se o `gpg` mostrar erro, não use o que ficou na pasta: apague `instalador.zip` e repita.

## Instalar

```bash
cd instalador/pendrive-*
sudo bash instalar.sh
```

O guia completo está em `GUIA-TI.html`, na mesma pasta. O servidor não precisa de internet.
