# Painel (versão 2.0, Linux): instalação e atualizações

Arquivos criptografados, para a equipe de TI. Sem a senha, eles não abrem. A senha é a mesma para todos e é entregue por outro canal, diretamente à TI.

| Situação do servidor | O que usar | Arquivo |
|---|---|---|
| Ainda não tem o painel | **1. INSTALAÇÃO NOVA** | `instalador-2026.12.23.zip.gpg` |
| Já tem a versão 2026.12.23 | **2. ATUALIZAÇÃO 01** | `ATUALIZACAO-01-2026.12.24.zip.gpg` |

Os arquivos ficam em **Releases**. Ignore "Source code". Todo arquivo que começa com `ATUALIZACAO` é uma atualização. Aplique as atualizações na ordem do número.

## 1. INSTALAÇÃO NOVA (2026.12.23)

No servidor Linux, na pasta onde está o arquivo, confira e abra:

```bash
echo "3d8438bd2fdcd5e613dba3108b52f0a1faf8325320c09d6906a55e6564db3cb1  instalador-2026.12.23.zip.gpg" | sha256sum -c
gpg --no-symkey-cache --pinentry-mode loopback -o instalador.zip -d instalador-2026.12.23.zip.gpg && python3 -m zipfile -e instalador.zip instalador
```

Depois instale:

```bash
cd instalador/pendrive-*
sudo bash instalar.sh
```

O guia completo está em `GUIA-TI.html`, na mesma pasta.

## 2. ATUALIZAÇÃO 01 (de 2026.12.23 para 2026.12.24)

Só para servidor que já tem a versão 2026.12.23. Usuários, comentários e meses fechados são mantidos.

Na pasta onde está o arquivo, confira e abra:

```bash
echo "74e6a4b37b29094af27b47b55a8e9faad7951bb0c330e36e967247f938fd0d1a  ATUALIZACAO-01-2026.12.24.zip.gpg" | sha256sum -c
gpg --no-symkey-cache --pinentry-mode loopback -o atualizacao-01.zip -d ATUALIZACAO-01-2026.12.24.zip.gpg && python3 -m zipfile -e atualizacao-01.zip atualizacao-01
cd atualizacao-01/ATUALIZACAO-01-*
```

**Antes de atualizar, leia `LEIA-PRIMEIRO-ATUALIZACAO.md`, nessa pasta.** Depois rode:

```bash
sudo bash instalar.sh
```

O instalador reconhece o painel já instalado, mostra a versão atual e a nova, e pede confirmação.

## Ao abrir os arquivos

- A conferência precisa mostrar `OK` (ou `SUCESSO`). Se não mostrar, baixe de novo.
- A senha não aparece ao digitar. Os hifens fazem parte dela.
- Se o `gpg` mostrar erro, apague o `.zip` que ele criou e repita.
- O servidor não precisa de internet.
