# Menu de Autologin PW

Menu em batch para jogadores de Perfect World: login em lote, logout geral, atraso entre contas e atalhos úteis.

> [!IMPORTANT]
> Sem vínculo com a Level UP. Feito pra ajudar a comunidade.

## O que faz

| Recurso | Detalhe |
|---------|---------|
| Login em lote | Sobe várias contas em sequência |
| Logout geral | Desloga todas de uma vez |
| Delay | Timeout configurável entre um login e outro |
| Atalhos | Spoiler Perfeito e Minha Conta Level UP |

## Configurar

Abra o `.bat` num editor de texto (Notepad++, VS Code, o que for).

### 1. Contas (`start` + `echo`)

Cada conta precisa do atalho do autologin e de um rótulo no console:

```bat
start D:\Pasta\Contas\'Ly~.lnk
echo Ly~ logado
timeout /t %TIMEOUT% /nobreak > nul

start D:\Pasta\Contas\Ly[PSY].lnk
echo Ly[PSY] logado
timeout /t %TIMEOUT% /nobreak > nul
```

> [!NOTE]
> Pode colocar quantas quiser. O modelo do menu trabalha bem com **até 10 contas por opção**.

### 2. Títulos do menu

Troque `Título 01`, `02`, `03` pelos nomes dos seus grupos:

```bat
echo ⢸ %ESC%[7m%ESC%[1m%ESC%[5m01.%ESC%[0m%ESC%[32m PT FARM                        ⢸
echo ⢸ %ESC%[7m%ESC%[1m%ESC%[5m02.%ESC%[0m%ESC%[32m PT DANÇA                       ⢸
echo ⢸ %ESC%[7m%ESC%[1m%ESC%[5m03.%ESC%[0m%ESC%[32m PT CASINHAS                    ⢸
```

Salva, roda o `.bat`, pronto.

## Créditos

Feito por **Heyash**. Sugestões: **unrl.**, **Medaline**, **kula1840**.

Discord: **Heyash** (ou **Ly~** no Discord da Level UP).
