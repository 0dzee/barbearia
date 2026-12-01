# BarberPro 💈

Sistema web de agendamento e gerenciamento para uma barbearia.

## Demonstração de portfólio

O arquivo `index.html` na raiz é uma demonstração estática e interativa do
BarberPro. Para publicá-la sem servidor Java:

1. Envie o projeto para um repositório GitHub.
2. No repositório, abra **Settings → Pages**.
3. Em **Build and deployment**, escolha **Deploy from a branch**, selecione a
   branch publicada e a pasta **/(root)**, e salve.
4. Abra o endereço `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

O GitHub mostra o código HTML quando alguém clica em `index.html` na lista de
arquivos. O site renderizado abre pelo endereço do GitHub Pages. Essa demonstração
não inicia o backend Spring: formulários e agendamentos são simulados no navegador
e gravados somente no `localStorage` daquele visitante. Não use dados reais; o
login exibido serve apenas para navegar pela interface.

Para testar a demonstração sem publicá-la, basta abrir `index.html` num navegador.
O site publicado pelo GitHub Pages não precisa que você ligue o servidor local.

## Tecnologias

- Java 21
- Spring Boot 3.5.7
- Maven
- Spring MVC e Thymeleaf
- Spring Data JPA / Hibernate
- Spring Security
- MySQL
- HTML, CSS e JavaScript

## Pré-requisitos

1. JDK 21 instalado.
2. Visual Studio Code com Extension Pack for Java (opcional).

## Banco de dados

Por padrão, o aplicativo usa H2 em arquivo (`./data/barberpro`), então funciona
localmente sem instalar MySQL e mantém os dados após reiniciar. Para usar MySQL,
configure `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` e `DB_DRIVER` (com
`com.mysql.cj.jdbc.Driver`). O banco precisa existir previamente.

## Executar no VS Code

1. Abra a pasta `BarberPro` no VS Code.
2. Aguarde o Java Extension Pack importar o projeto Maven.
3. Execute `BarberProApplication.java` pelo botão Run, ou use o terminal:

```bash
mvn spring-boot:run
```

4. Acesse http://localhost:8080

Cadastre uma conta, entre e solicite um horário. Serviços de exemplo e um
barbeiro são cadastrados automaticamente na primeira inicialização. O console
H2 fica desativado por padrão; para habilitá-lo localmente, defina
`H2_CONSOLE_ENABLED=true` antes de iniciar.

## Estrutura

- `controller`: recebe requisições web.
- `model`: entidades persistidas no banco.
- `repository`: acesso aos dados com Spring Data JPA.
- `service`: regras de negócio.
- `templates`: páginas Thymeleaf.
- `static`: CSS, JavaScript e imagens.

## Estado atual

O cadastro e login de clientes, agendamento online e painel administrativo estão
implementados. O painel oferece dashboard com totais e agenda diária/semanal/
mensal, criação/edição/cancelamento de reservas, cadastro e histórico de clientes,
gestão de serviços e barbeiros, configuração do funcionamento e alteração do
e-mail e senha administrativos.

### Primeiro acesso do administrador

Antes de iniciar o aplicativo pela primeira vez, defina as variáveis no
PowerShell (escolha seu próprio e-mail e senha; use pelo menos 12 caracteres):

```powershell
$env:BARBERPRO_ADMIN_EMAIL="dono@seudominio.com"
$env:BARBERPRO_ADMIN_PASSWORD="escolha-uma-senha-forte"
java -jar target\barberpro-portfolio.jar
```

O sistema cria a conta ADMIN na primeira inicialização. Use um e-mail que não
esteja cadastrado como cliente. Entre em `/login` com
essas credenciais; o painel exclusivo abre automaticamente. O endereço do painel
é `/admin/agendamentos`. As variáveis precisam estar definidas na janela do
PowerShell que inicia o sistema. Não use o cadastro público para criar admins.

Depois da primeira entrada, você pode alterar o e-mail e a senha em **Minha
conta** dentro do painel. A aplicação pede a senha atual e encerra a sessão para
que você entre novamente com as credenciais novas. As alterações ficam salvas
no banco; não é necessário mudar as variáveis de ambiente novamente.

Em **Minha conta**, o dono altera seu acesso. Na **Agenda**, consulte períodos,
edite ou cancele horários e adicione agendamentos para clientes existentes. Em
**Clientes**, cadastre clientes (com senha inicial para o acesso deles) e consulte
seu histórico. As demais abas permitem atualizar serviços, equipe e dias/horas
abertos. As reservas respeitam a configuração de funcionamento e não permitem
conflitos para o mesmo profissional.

> Segurança: não coloque senhas reais do banco no GitHub. Use variáveis de ambiente.
> Para produção, substitua `ddl-auto=update` por migrations e `ddl-auto=validate`.


## Correção e configuração do VS Code

O arquivo `SecurityConfig.java` usa a configuração lambda do Spring Security 6,
compatível com Spring Boot 3.5.x. O workspace foi configurado para atualizar
automaticamente o classpath Java a partir do `pom.xml`.

Se o editor ainda sublinhar imports do Spring, mas o Maven executar o projeto:

1. Salve todos os arquivos (`Ctrl+K`, depois `S`, ou `Ctrl+S` em cada arquivo).
2. Abra a paleta (`Ctrl+Shift+P`) e execute `Java: Clean Java Language Server Workspace`.
3. Após reiniciar o VS Code, execute `Maven: Reload Projects`.
4. No terminal integrado, na pasta que contém `pom.xml`, execute `mvn clean compile`.

O resultado de `mvn clean compile` é a verificação decisiva do compilador.
Se falhar, copie a primeira mensagem `[ERROR]` completa do terminal. A aba
**Problems** do editor pode mostrar erros de indexação do Java Language Server
que não correspondem a erros reais de compilação.

## Importante sobre segurança

As rotas da aplicação exigem login, exceto a página inicial e cadastro. As
senhas são armazenadas com BCrypt. Para produção, configure HTTPS, backups,
migrações de banco.
