# 🛠️ Git Cheat Sheet

Guia rápido de comandos Git para os seus estudos e dia a dia.

---

## 📦 1. Stage e Commits Básicos

| Comando | Descrição |
| :--- | :--- |
| `git status` | Permite ver o que foi alterado e o que está no stage. |
| `git add <arquivo>` | Adiciona novos arquivos ao stage. |
| `git add .` | Adiciona todos os arquivos ao commit. |
| `git commit -m "<texto da mensagem>"` | Commita os arquivos da área de stage. |
| `git commit --amend -m "<nova mensagem>"` | Corrige a mensagem do último commit que você acabou de fazer (antes de dar o push). |

---

## 🌿 2. Gerenciamento de Branches

| Comando | Descrição |
| :--- | :--- |
| `git branch <nome de branch>` | Permite a criação de uma nova branch. |
| `git checkout <branch>` | Permite a troca e a criação de novas branches. |
| `git switch <branch>` | Troca para uma branch existente. |
| `git switch -c <branch>` | Cria uma nova branch e já troca para ela (substituto moderno do `git checkout -b`). |
| `git merge <branch>` | Traz as alterações da branch especificada para a sua branch atual. |

---

## 🛰️ 3. Sincronização Remota

| Comando | Descrição |
| :--- | :--- |
| `git push -u origin <branch>` | Envia o commit para a branch. *(Não é recomendado em ambiente corporativo)*. O `-u` cria um vínculo entre a branch local e a remota. |
| `git pull` | Traz as novidades do repositório remoto para o seu computador. |
| `git fetch` | Baixa as atualizações do servidor, mas não altera seu código (bom para ver o que mudou antes de fazer o merge). |

---

## ⏪ 4. Desfazendo Alterações

| Comando | Descrição |
| :--- | :--- |
| `git restore <arquivo>` | Descarta as mudanças locais em um arquivo específico (volta ao que estava no último commit). |
| `git restore --staged <arquivo>` | Tira o arquivo do "stage", mas mantém as alterações no código. |
| `git checkout HEAD` | Descarta todas as alterações não commitadas e reverte ao estado do último commit. |
| `git checkout HEAD <arquivo>` | Reverte um arquivo para a última versão comitada. |
| `git reset --hard HEAD` | **⚠️ Cuidado!** Apaga todas as alterações que não foram commitadas e volta o projeto ao estado exato do último commit. |

---

## 🔍 5. Histórico e Informações

| Comando | Descrição |
| :--- | :--- |
| `git log --oneline` | Mostra o histórico de commits de forma resumida e limpa. |