## Aula Prática — Git Local (sem GitHub)

Aprenda a usar o **Git** localmente, criar *commits*, *branches* e manipular o histórico de forma segura e profissional.

---

###  Objetivo

Saber sobre  Git e aplicá-los em um fluxo de trabalho real, com exemplos práticos e explicações.

---

### 1. Clonagem e Configuração
Clonagem um processo de copiar um repositório  do (GitHub) para o seu computador.
Etapas 

 Etapas:
 
Enviar o Branch para o GitHub	Digite: 

git push -u origin documentacao-colaboracao:	Envia o novo branch para o repositório GitHub.


Ver Branches	Digite:

git branch -a: Mostrando todos os branches locais e remotos.

Ver Status dos Arquivos	Digite:

git status	Verifica o que mudou no seu repositório arquivos modificados, adicionados ou não rastreados.

2- Adicione as seções sobre:
Como integrar o Git Local ao GitHub: (Comandos de clone, add, commit, push).

Ex:

<img width="424" height="37" alt="image" src="https://github.com/user-attachments/assets/52db80bf-a89f-48f4-9d24-834d4b66f742" />


3- Criar um commit

Crie um snapshot das alterações feitas (uma versão salva do projeto):

Ex:


<img width="427" height="98" alt="image" src="https://github.com/user-attachments/assets/1f6816ad-43ac-4e3d-ad42-48db9bc06ba2" />


4- Enviar as alterações para o GitHub

Envie suas alterações locais para o repositório remoto:
Ex:


<img width="619" height="212" alt="image" src="https://github.com/user-attachments/assets/84f152fd-26ea-41c3-8861-eae198e08fab" />



### 5. GitFluence
Site para ajudar pessoas em codigos Git, servindo como um assistente de linha de comandos.

Ex:

<img width="258" height="63" alt="image" src="https://github.com/user-attachments/assets/64535d9a-943d-4abc-9aab-521332c06390" />



###  6. Configuração inicial

Esses comandos Registra seu nome, e-mail e editor padrão como vscode para registrar *commits* corretamente:

<img width="399" height="51" alt="image" src="https://github.com/user-attachments/assets/745dbb33-dfe1-46f5-b707-d3523e38415b" />.

<img width="404" height="50" alt="image" src="https://github.com/user-attachments/assets/d3c1f19f-f5a8-4cc8-8110-fc38016a2b1b" />.

<img width="382" height="56" alt="image" src="https://github.com/user-attachments/assets/59c2825f-e12d-49eb-a590-71e62ff2e83e" />.

<img width="434" height="358" alt="image" src="https://github.com/user-attachments/assets/958c08d5-9863-4a14-a916-93dd426997b1" />.



 O comando `git config --list` exibe todas as configurações atuais.

---

###  7. Criar e iniciar um repositório

Crie uma pasta para o projeto e inicialize o Git:

<img width="384" height="43" alt="image" src="https://github.com/user-attachments/assets/74559aab-bca6-4060-a527-f7da0a0981d2" />
Criar o projeto com MKDIR projeto



<img width="352" height="46" alt="image" src="https://github.com/user-attachments/assets/79b4456b-276f-4fa8-b4d4-99a3eed436f2" />Entrar no projeto com cd projeto




<img width="451" height="66" alt="image" src="https://github.com/user-attachments/assets/d27152ad-ccea-4375-967e-7869b0e58a53" /> Git init inicia o repositorio 



 Isso cria a pasta oculta `.git`, onde o Git armazena o histórico do repositório.

---

###  8. Alterar o nome da branch padrão

Por padrão, o Git cria a branch `master`. Vamos mudar para `main`:


<img width="459" height="45" alt="image" src="https://github.com/user-attachments/assets/2c47e496-cc3f-4a1c-9665-13a56afa3334" />.

<img width="435" height="56" alt="image" src="https://github.com/user-attachments/assets/187fa85a-e44f-48a9-a2c3-e9247585e7cf" />.



 Isso define `main` como a branch padrão para todos os novos repositórios.

---

###  9. Criar arquivos e verificar status


<img width="434" height="73" alt="image" src="https://github.com/user-attachments/assets/9e24c85c-252b-4a04-ace3-2b1b1269cc4f" />.


<img width="451" height="47" alt="image" src="https://github.com/user-attachments/assets/20172f9f-6e42-4d9f-82e0-ce37490b9923" />.



 O comando `git status` mostra arquivos novos, modificados ou prontos para *commit*.

---

###  10. Adicionar arquivos à área de staging


<img width="435" height="60" alt="image" src="https://github.com/user-attachments/assets/7c68acf2-565b-48f0-b918-aff2cf84c707" />  Adiciona um arquivo 
  
<img width="423" height="34" alt="image" src="https://github.com/user-attachments/assets/1c4f31f2-7f45-4504-b5e2-c5f29e017146" /> Adiciona todos os arquivos
         


 A área de *staging* é onde ficam os arquivos prontos para o próximo *commit*.

---
###  11. Fazer o primeiro commit


<img width="448" height="101" alt="image" src="https://github.com/user-attachments/assets/9f598760-7028-4991-a062-2d7814a17910" />



 Cada *commit* é uma versão salva do seu projeto.

---

###  12. Ver histórico e detalhes

```bash
git log
git log --oneline
git show
```

 `git log` mostra o histórico de *commits*. Use `--oneline` para visualizar de forma resumida.

---

###  8. Editar arquivos e registrar alterações

```bash
echo "Adicionando nova linha" >> readme.txt
git status
git diff
git add readme.txt
git commit -m "Atualiza readme.txt com nova linha"
```

 `git diff` mostra o que mudou entre a versão anterior e a atual.

---

###  13. Desfazer mudanças

```bash
git restore readme.txt              # Desfaz alterações 
git restore --staged readme.txt     # Remove da área de staging
```

 Útil para corrigir erros antes de um *commit*.

---

###  14. Criar e alternar entre branches

```bash
git branch                      # Lista branches
git branch nova_funcionalidade  # Cria uma nova branch
git switch nova_funcionalidade  # Muda para ela
```

 Cada *branch* é uma linha de desenvolvimento independente.

---

###  15. Fazer commit em outra branch

```bash
echo "Nova feature" > feature.txt
git add feature.txt
git commit -m "Adicionar nova feature"
```

 Assim você testa novas ideias sem afetar o código principal.

---

###  16. Voltar e mesclar mudanças

```bash
git switch main
git merge nova_funcionalidade
```

 Junta as alterações da *branch* `nova_funcionalidade` na `main`.

---

### 🗑️ 17. Excluir branches locais

```bash
git branch -d nova_funcionalidade
```

 Limpa branches antigas já mescladas.

---

###  18. Ignorar arquivos com `.gitignore`

Crie um arquivo `.gitignore` para evitar enviar arquivos desnecessários:

```bash
echo "*.log\n*.tmp\nnode_modules/" > .gitignore
git add .gitignore
git commit -m "Adicionar arquivo .gitignore"
```

 O Git vai ignorar todos os arquivos e pastas que corresponderem a essas regras.

---

### 19. Visualizar informações úteis

```bash
git status
git diff
git show HEAD
```

---


### 20. Psso 3 Integração e Colaboração
1. Clonar o Repositório



Use o comando abaixo para baixar o projeto do GitHub para o seu computador:

git clone https://github.com/usuario/nome-do-repositorio.git




Esse comando cria uma cópia completa do projeto localmente, com todos os arquivos e histórico.

2. Verificar o Status



Entre na pasta do projeto e veja o que mudou:
```bash
cd nome-do-repositorio
git status
```



O Git mostrará quais arquivos foram alterados, criados ou removidos.

3. Adicionar Arquivos (Preparar para Commit)



Adicione os arquivos que você quer salvar:
```bash
git add nome-do-arquivo
```



Ou, para adicionar todos de uma vez:

git add .




Isso coloca as mudanças na área de preparação (staging).

4. Criar um Commit (Salvar Mudanças Locais)



Crie um “checkpoint” com uma mensagem explicando a mudança:
```bash
git commit -m "Descrição curta e clara da alteração"
```



Exemplo:

git commit -m "Adiciona nova seção de documentação no README"

5. Enviar para o GitHub (Push)



Depois de salvar localmente, envie para o repositório remoto:
```bash
git push origin main
```



Esse comando envia seus commits locais para o GitHub.

 6. Atualizar o Projeto (Pull)



Antes de começar a fazer novas alterações, atualize seu repositório local:
```bash
git pull origin main
```



Assim você garante que está trabalhando com a versão mais recente e evita conflitos.
