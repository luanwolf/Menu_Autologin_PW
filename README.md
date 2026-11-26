# Menu de Autologin PW

Batch pra Perfect World: login em lote, logout geral, delay entre contas e atalhos pro Spoiler Perfeito / Minha Conta Level UP.

> [!IMPORTANT]
> Sem vínculo com a Level UP. É só pra comunidade.

## Configurar

Abre o `.bat` num editor de texto (Notepad++, VS Code, o que for).

### Contas (`start` + `echo`)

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
> Pode colocar quantas quiser. O menu trabalha bem com até 10 contas por opção.

### Títulos do menu

Troca `Título 01`, `02`, `03` pelos nomes dos seus grupos:

```bat
echo ⢸ %ESC%[7m%ESC%[1m%ESC%[5m01.%ESC%[0m%ESC%[32m PT FARM                        ⢸
echo ⢸ %ESC%[7m%ESC%[1m%ESC%[5m02.%ESC%[0m%ESC%[32m PT DANÇA                       ⢸
echo ⢸ %ESC%[7m%ESC%[1m%ESC%[5m03.%ESC%[0m%ESC%[32m PT CASINHAS                    ⢸
```

Salva e roda o `.bat`.

## Créditos

**Heyash**. Sugestões: **unrl.**, **Medaline**, **kula1840**.

Discord: **Heyash** (ou **Ly~** no Discord da Level UP).
