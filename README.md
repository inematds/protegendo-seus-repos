# 🛡️ Protegendo seus repos

[![Protegendo seus repos](guia/assets/banner.jpg)](https://inematds.github.io/protegendo-seus-repos/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

Este é um guia para quem guarda código no GitHub (ou em qualquer serviço parecido) e quer estar pronto para o dia em que a conta for bloqueada ou invadida. Ele explica por que copiar tudo para outra conta do mesmo serviço protege pouco e mostra um desenho em três camadas: uma cópia em outra empresa, fotos datadas num disco seu e, se quiser, um servidor próprio. Traz os comandos do git para cada passo, os limites dos planos grátis e o que mudaria se você saísse do GitHub de vez. Não precisa instalar nada para ler: é a visão e o método, prontos para você aplicar.

## 📖 Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/protegendo-seus-repos/guia/**

A visão inteira, em texto corrido: [docs/VISAO.md](docs/VISAO.md).

## A ideia em 30 segundos

- **Outra conta no GitHub protege pouco:** é a mesma empresa, os tokens costumam estar na mesma máquina e um espelho automático copia o estrago.
- **Regra 3-2-1:** 3 cópias, 2 lugares, 1 fora de casa — e pelo menos uma cópia que a sua máquina do dia a dia não consegue apagar.
- **Três camadas:** GitLab numa conta sem vínculo (token que envia mas não apaga) + fotos datadas num disco seu + Forgejo numa VPS (opcional).
- **Teste a volta** com 3 repos antes de precisar dela.
- **Migrar de vez** custa caro (links, Pages, CI, deploy). O que tira a dependência de verdade é um **domínio próprio** na frente das páginas.

## Camada extra: o trabalho dos seus agentes

O código está salvo, mas as sessões, memórias e regras do Claude Code e do Codex ficam só no seu computador. O script [`backup-sessoes.sh`](https://github.com/inematds/execucao-longa/blob/main/tools/backup-sessoes.sh), do projeto execucao-longa, faz uma cópia diária em outro disco, nunca apaga o espelho e tem comando de restauração. Ele não usa IA.

Conversas podem conter chaves coladas: restrinja o acesso à cópia. Disco na mesma máquina não cobre perda da máquina. Os chats do claude.ai não entram.

## Quanto custa

O guia é gratuito e o básico funciona com programas livres e os planos grátis do GitHub e do GitLab, sem gastar IA. Você precisa ter um disco com espaço. Só paga se quiser alugar um servidor (VPS) para a cópia fora de casa ou um plano maior: confira o preço no site oficial.

- **🧠 IA:** Nenhuma etapa usa IA. Você não precisa de assinatura de IA nem gasta limite de plano.
- **⚙️ Programa, sem IA:** O git e a rotina diária rodam no seu computador: fazem o espelho, a foto do dia e a limpeza das fotos antigas. Não gastam IA.
- **🔌 Serviço externo:** GitHub (lista e baixa os repos) e GitLab (recebe a cópia). O plano grátis dos dois atende, com limites de tamanho. A VPS é opcional e paga.

## O processo, do início ao fim

| # | Passo | Comando principal | Quem faz |
|---|---|---|---|
| 1 | Prevenção: 2FA, faxina de tokens e chaves, proteção de branch | painel da conta | 🧠 você |
| 2 | Criar a conta de backup sem vínculo (GitLab, e-mail e telefone novos) | gitlab.com → Register | 🧠 você |
| 3 | Gerar o token do GitLab só de envio (`read_repository` + `write_repository`) e o do GitHub só de leitura, guardados em `tokens.env` (chmod 600) | GitLab: avatar → Edit profile → Access tokens · GitHub: Settings → Developer settings → Fine-grained tokens | 🧠 você |
| 4 | Espelho local de cada repo | `git clone --mirror <url> /backup/espelho/<repo>.git` | ⚙️ script |
| 5 | Atualizar o espelho todo dia | `git -C <espelho> remote update --prune` | ⚙️ timer |
| 6 | Foto do dia | `mkdir -p <data>` + `git -C <espelho> bundle create <data>/<repo>.bundle --all` | ⚙️ timer |
| 7 | Enviar para o GitLab (cria o projeto privado no 1º envio) | `git -C <espelho> push <url-gitlab> --all` + `--tags` | ⚙️ timer |
| 8 | Antes da cópia completa: testar a volta com 3 repos e ver os maiores (GitLab grátis: 10 GiB por projeto, 5 GiB por envio) | `gh repo list <conta> --json name,diskUsage` + os comandos do passo 11 | 🧠 você |
| 9 | Primeira cópia completa à mão, depois a rotina no relógio todo dia | `/backup/rotina-diaria.sh` + cron `0 3 * * *` | ⚙️ timer |
| 10 | Cópia semanal fora de casa: a VPS puxa as fotos (ou Forgejo) | na VPS: `rsync -a usuario@sua-maquina:/backup/fotos/ /backup/fotos/` | ⚙️ timer |
| 11 | Todo mês: testar a restauração com 3 repos sorteados | `ls /backup/espelho \| shuf -n 3` + `git clone --mirror <bundle>` + `git push <url> --all` + `--tags` | 🧠 você |
| 12 | Copiar para outro disco as sessões dos agentes (ver a camada extra) | `backup-sessoes.sh` (projeto execucao-longa) | ⚙️ timer |

## Licença

Texto sob [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Feito pelo [INEMA.CLUB](https://inema.club) — conteúdo aberto e gratuito.
