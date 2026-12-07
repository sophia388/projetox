# Old Fly · Guia de início

Este guia leva o projeto do zero até o sistema funcionando: onde fica cada parte, o que instalar,
como subir o banco e o backend, como abrir o site e, se você tiver o hardware, como gravar e
testar o dispenser. No fim há uma lista de problemas comuns e como resolver cada um.

Tudo foi pensado para **Windows**, num único computador que roda o banco, o backend e o site.

> **Equipe Mind Fly** · Sophia (full stack e analista) · Lucas (backend e líder) · Rafael (frontend e designer)

---

## 1. O que é o Old Fly

O Old Fly ajuda idosos a tomarem os remédios nos horários e nas doses certas. O projeto nasceu da
persona **Geraldo, 67 anos**, que esquece horários e doses e tem dificuldade para organizar os dias
e as compras de remédios.

O sistema tem três tipos de usuário:

| Perfil | O que faz |
|---|---|
| **Idoso** | Vê seus remédios, recebe o alarme no horário e confirma que tomou |
| **Cuidador** | Acompanha quem cuida (tem conta e login próprios no sistema) |
| **Admin** | Gerencia todos os usuários e escolhe a qual idoso o dispenser físico pertence |

Principais recursos:

- Login e cadastro, com senhas ocultas nas listagens
- Cadastro de remédios (até 8 containers por idoso), receitas e estoque
- Agenda de horários, com geração automática por intervalo
- Alarme com som, vibração e aviso na tela (enquanto o site está aberto)
- **Dispenser físico** (ESP8266 + 2 motores) que libera o remédio no horário

---

## 2. Estrutura do projeto

O repositório do GitHub tem só o `README.md` e um arquivo **`.zip`** com o projeto. Depois de extrair,
o código fica numa pasta chamada **`OldFly`** (ela aparece dentro de várias pastas aninhadas).

```
OldFly/
├── index.html                       redireciona para o frontend
├── backend/AcessoBackEnd/           API Spring Boot (Java)
│   ├── pom.xml                      dependências (Maven)
│   ├── mvnw / mvnw.cmd              Maven Wrapper (não precisa instalar o Maven)
│   ├── dispenser.local.properties   configuração local do dispenser (não compartilhar)
│   └── src/
│       ├── main/java/com/usuarios/AcessoBackEnd/
│       │   ├── controller/          rotas REST (auth, admin, cuidador, idoso, medicamentos,
│       │   │                        receitas, estoque, dispenser)
│       │   ├── service/             regras de negócio
│       │   ├── entity/              tabelas do banco (JPA)
│       │   ├── repository/          acesso ao banco
│       │   ├── dto/                 formatos de entrada e saída da API
│       │   ├── scheduler/           revisão periódica dos remédios (fim de tratamento)
│       │   ├── security/            JWT
│       │   ├── config/              dados de demonstração e configuração do dispenser
│       │   └── exception/           tratamento de erros
│       ├── main/resources/
│       │   ├── application.properties
│       │   └── static/              cópia do frontend servida pelo próprio backend
│       └── test/                    testes do backend
├── frontend/old-fly-com-acessos/    site (HTML, CSS e JavaScript puros)
│   ├── index.html                   tela de login e cadastro
│   ├── paginas/                     medicamento.html e estoque.html
│   ├── js/                          auth, alarm, schedule, medicamento, estoque, dispenser, validation
│   ├── css/
│   ├── assents/                     logo e o som do alarme
│   └── tests/                       testes do frontend (Node)
├── database/BANCO_DE_DADOS.sql      cria o banco `sistema_usuarios`
├── firmware/
│   ├── oldfly_dispenser/            código do ESP8266 (.ino) e config.example.h
│   ├── configurar-dispenser.ps1     gera a configuração local (Wi-Fi + token)
│   ├── iniciar-backend.ps1          sobe o backend já configurado para o dispenser
│   └── README.md                    guia completo do dispenser
└── docs/COMO_RODAR.txt
```

### Como as partes conversam

1. O **site** (navegador) chama a API do backend em `http://<host>:8080`.
2. O **backend** grava tudo no **MySQL** (banco `sistema_usuarios`). As tabelas são criadas sozinhas.
3. Um **agendador** do backend revisa os remédios a cada minuto (por exemplo, para encerrar tratamentos
   de antibióticos que já passaram do período). Os alarmes na tela são calculados pelo site.
4. O **ESP8266** consulta o backend pelo Wi-Fi a cada ~2 segundos (`/api/dispenser/...`).
5. Quando chega o horário, o backend (que usa o horário de São Paulo) libera **um comando** para o container 1 ou 2.
6. A placa pede autorização, gira o motor correspondente (2048 passos) e confirma o resultado.
7. O site mostra o histórico e o estado do dispenser na Dashboard.

---

## 3. O que instalar no PC (uma vez)

| Programa | Para quê | Observação |
|---|---|---|
| **JDK (Java)** | rodar o backend | O `pom.xml` pede **Java 25**. Confira com `java -version` |
| **MySQL 8** + **MySQL Workbench** | banco de dados | Anote a senha do usuário `root` |
| **VS Code** + extensão **Live Server** | abrir o site | Precisa abrir por HTTP, não por `file://` |
| **IntelliJ** ou **Spring Tool Suite** | rodar o backend pela IDE | Opcional: dá para rodar pelo `mvnw.cmd` |
| **Node.js 18+** | testes do frontend | Opcional |
| **Arduino IDE 2** | gravar o ESP8266 | Só para quem for usar o dispenser físico |

---

## 4. Banco de dados (MySQL)

1. Abra o **MySQL Workbench** e conecte no seu servidor local.
2. Execute o arquivo `database/BANCO_DE_DADOS.sql` (ou só estas duas linhas):

```sql
CREATE DATABASE IF NOT EXISTS sistema_usuarios;
USE sistema_usuarios;
```

As **tabelas não precisam ser criadas à mão**: o Spring Boot cria e atualiza tudo sozinho
(`spring.jpa.hibernate.ddl-auto=update`).

---

## 5. Backend

### 5.1 Conferir a senha do MySQL

Abra `backend/AcessoBackEnd/src/main/resources/application.properties` e confira:

| Propriedade | O que é |
|---|---|
| `spring.datasource.username` | usuário do MySQL (padrão `root`; pode vir da variável `DB_USERNAME`) |
| `spring.datasource.password` | **senha do MySQL.** Troque pela sua se for diferente da que está no arquivo |
| `server.port` | porta da API (`8080`) |

> Dica: em vez de gravar a senha no arquivo, use variáveis de ambiente (`DB_USERNAME` e a senha
> equivalente) e evite enviar a sua senha para o GitHub.

### 5.2 Subir a API

**Pela IDE (IntelliJ ou STS):** abra a pasta `backend/AcessoBackEnd` e rode a classe
`AcessoBackEndApplication`.

**Pelo terminal (PowerShell):**

```powershell
cd backend\AcessoBackEnd
.\mvnw.cmd spring-boot:run
```

Quando subir, a API responde em **http://localhost:8080**.

### 5.3 Dados de demonstração

Na primeira vez, com o banco **vazio**, o backend cria três usuários e alguns remédios de exemplo:

| Perfil | Usuário | Senha |
|---|---|---|
| Admin | `admin.oldfly` | `admin123` |
| Cuidador | `cuidador.ana` | `cuidado123` |
| Idoso | `idoso.joao` | `joao123` |

Para desligar os dados de exemplo, use `oldfly.dados-iniciais.enabled=false`.
**Troque essas senhas antes de qualquer uso real.**

### 5.4 Principais rotas

| Área | Rotas |
|---|---|
| Login | `POST /auth/login` · `GET /auth/usuarios` |
| Usuários | `/admin`, `/cuidador`, `/idoso` (cada um com `POST`, `GET`, `GET /{id}`, `PUT /{id}`, `DELETE /{id}`) |
| Remédios | `/medicamentos` (CRUD completo) |
| Estoque | `GET` e `PUT /estoque/medicamento/{medicamentoId}` |
| Receitas | `/receitas` (CRUD completo) |
| Dispenser | `GET /api/dispenser/status` (só mostra o estado, não mexe nos motores) |

---

## 6. Frontend (o site)

1. Abra a pasta `OldFly` no **VS Code**.
2. Clique com o botão direito em `index.html` > **Open with Live Server**.
   (Ou abra direto `frontend/old-fly-com-acessos/index.html`.)
3. A primeira tela é **Login + Cadastro**. Entre com um dos acessos da seção 5.3.

O site descobre o endereço da API sozinho (`http://<mesmo host da página>:8080`), então o backend
precisa estar rodando **no mesmo computador** (ou no host que você abriu no navegador).

Depois de alterar código Java, **reinicie** o `AcessoBackEndApplication` e atualize a página com
**Ctrl+F5**.

### Primeiro uso

1. Entre como **admin** ou **cuidador**.
2. Cadastre um **medicamento**: nome, dose, horários (manual ou geração automática por intervalo),
   estoque e período do tratamento. O sistema escolhe sozinho o container (1 a 8).
3. Veja o remédio na **Dashboard**, com o relógio e a contagem regressiva dos dois próximos alarmes.
4. Clique em **Testar alarme** para ver o som, a vibração e o aviso sem esperar o horário.
   Esse botão é só uma simulação na tela: ele **não** aciona o dispenser físico.
5. Use as páginas **Receitas** e **Estoque** para registrar receitas e atualizar quantidades.

> O alarme com som só funciona **enquanto o site está aberto no navegador**.

---

## 7. Testes automáticos

**Frontend** (precisa do Node.js), dentro de `frontend/old-fly-com-acessos`:

```powershell
node tests/schedule.test.js
node tests/alarm.test.js
node tests/validation.test.js
node --test tests/api.test.js
node --test tests/dispenser.test.js
```

**Backend**, dentro de `backend/AcessoBackEnd` (usa banco H2 em memória, não precisa do MySQL):

```powershell
.\mvnw.cmd test
```

---

## 8. Dispenser físico (ESP8266 + 2 motores)

Esta parte é **opcional**: o site e o backend funcionam sem o hardware. O guia completo, com todos os
detalhes, está em `firmware/README.md`. Aqui vai o resumo na ordem certa.

> **Segurança primeiro.** O dispenser libera remédio de verdade. Teste **sempre em simulação**
> antes de habilitar os motores, e teste o mecanismo **vazio e acompanhado** antes de usar comprimidos.

### 8.1 Como funciona

| Container do site | Motor | Pinos (ordem do `Stepper`) |
|---|---|---|
| 1 | Motor 1 | D1, D3, D2, D4 |
| 2 | Motor 2 | D5, D7, D6, D8 |

- Um ESP8266 atende **um idoso por vez**. O admin troca o idoso pela tela, sem regravar a placa.
- Os containers 3 a 8 existem no sistema, mas **não têm motor** neste aparelho.
- Cada horário válido autoriza **um ciclo** do motor (2048 passos, 8 RPM) e uma pausa de 3 segundos.
- O estoque **não** baixa sozinho: não há sensor de queda. Confira o estoque na mão.
- O computador, o MySQL, o backend e a placa precisam ficar ligados. O navegador pode ficar fechado.

### 8.2 Configurar Wi-Fi e token

Descubra o IPv4 do computador com `ipconfig` (use o adaptador da rede onde a placa vai ficar).
Se puder, **reserve esse IP no roteador**, porque se ele mudar a placa não encontra mais o backend.
`localhost` não funciona na placa.

Na pasta `OldFly`, rode (troque pelos seus dados):

```powershell
powershell -ExecutionPolicy Bypass -File .\firmware\configurar-dispenser.ps1 -Ssid "NOME_DO_WIFI" -IpComputador "192.168.1.100"
```

O script pede a senha do Wi-Fi sem mostrar, gera um token aleatório e cria dois arquivos locais:

- `firmware/oldfly_dispenser/config.local.h` (Wi-Fi, endereço do backend, token, modo simulação)
- `backend/AcessoBackEnd/dispenser.local.properties` (habilita o dispenser e guarda o mesmo token)

O token precisa ter **32+ caracteres** e ser **idêntico** nos dois arquivos.

**Estes dois arquivos têm senhas. Não envie para o GitHub.** (Veja o aviso na seção 11.)

### 8.3 Gravar o ESP8266

1. Arduino IDE > Preferências > URLs adicionais:
   `https://arduino.esp8266.com/stable/package_esp8266com_index.json`
2. Gerenciador de Placas: instale **esp8266 by ESP8266 Community**, versão **3.1.2**.
3. Gerenciador de Bibliotecas: instale **Stepper (Arduino)**, versão **1.1.3**.
4. Abra `firmware/oldfly_dispenser/oldfly_dispenser.ino`.
5. Placa: **NodeMCU 1.0 (ESP-12E Module)** e a porta USB correta.
6. Deixe `MODO_SIMULACAO = true` no `config.local.h` e grave.
7. Abra o Monitor Serial em **115200 baud**. Deve aparecer `Modo SIMULACAO`.

Os pinos D3, D4 e D8 influenciam a inicialização do ESP8266. Se a placa não ligar com os drivers
conectados, confira os níveis desses pinos. Use fonte própria para os motores, com GND em comum.

### 8.4 Subir o backend com o dispenser e escolher o idoso

```powershell
powershell -ExecutionPolicy Bypass -File .\firmware\iniciar-backend.ps1
```

Deixe o terminal aberto. Esse script sobe o backend com os **movimentos reais desligados**.
Se rodar pela IDE, defina o diretório de trabalho como `backend/AcessoBackEnd` (para carregar o
`dispenser.local.properties`).

Abra o site pelo Live Server (por HTTP), entre como **admin** e, na Dashboard, no painel
**Dispenser físico**:

1. Em **Este dispenser pertence a**, escolha o idoso.
2. Confira os remédios dos containers 1 e 2 e marque a confirmação.
3. Clique em **Salvar vínculo**.

### 8.5 Teste em simulação, depois com motor real

**Simulação:** cadastre um remédio de teste para o idoso escolhido, com estoque maior que zero e
horário 2 ou 3 minutos à frente. No horário, o painel deve mostrar **Conectado em simulação** e depois
**Simulação concluída**. Os motores ficam parados. Repita com o segundo container.

**Motor real** (só depois de a simulação funcionar):

1. No `config.local.h`, mude `MODO_SIMULACAO` para `false` e grave a placa de novo.
2. Pare o backend e inicie com:
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\firmware\iniciar-backend.ps1 -MotoresReais
   ```
3. Entre no site de novo e programe um **novo horário futuro** (um horário já simulado não é reaproveitado).
4. No horário, o motor do container gira um ciclo e aparece **Ciclo do motor concluído**.

Para checar a rede, abra no celular (mesmo Wi-Fi) `http://IP_DO_COMPUTADOR:8080/api/dispenser/status`.

---

## 9. Ordem para ligar tudo no dia

1. Conectar o computador na rede da placa e rodar `ipconfig` (o IPv4 precisa ser o mesmo gravado na placa).
2. Conferir que o **MySQL** está rodando.
3. Subir o backend (`AcessoBackEndApplication`, ou `iniciar-backend.ps1` se usar o dispenser).
4. Abrir o `index.html` pelo Live Server e entrar como admin.
5. Ligar o ESP8266 e conferir no painel **Dispenser físico** que ele aparece conectado.

---

## 10. Problemas comuns e soluções

### Backend e banco

| Sintoma | Causa | Solução |
|---|---|---|
| O site mostra erro de conexão | Backend desligado | Confirme que o Spring Boot está rodando na porta 8080 |
| Erro `Access denied for user 'root'` ao subir | Senha do MySQL diferente da configurada | Ajuste `spring.datasource.password` no `application.properties` |
| Erro de conexão com o MySQL | MySQL desligado | Ligue o serviço do MySQL |
| Erro de versão do Java / `invalid target release` | JDK mais antigo que o exigido no `pom.xml` | Instale o JDK pedido (Java 25) e confira com `java -version` |
| Porta 8080 já em uso | Outra instância do backend aberta | Feche a instância antiga e suba de novo |
| Mudei o código Java e nada mudou | Backend não foi reiniciado | Reinicie a aplicação e use Ctrl+F5 no navegador |
| Os usuários de exemplo não aparecem | O banco já tinha dados | Os dados de demonstração só entram em banco vazio |

### Site

| Sintoma | Causa | Solução |
|---|---|---|
| Troca de vínculo não funciona | Página aberta como `file://` | Abra pelo Live Server (HTTP) |
| Site pede login de novo ao salvar o vínculo | Sessão do admin expirou ou o backend reiniciou | Saia e entre novamente |
| Alarme não toca | Navegador bloqueou o som ou a página está fechada | Mantenha o site aberto e clique na página uma vez para liberar o áudio |

### Dispenser

| Sintoma | Causa | Solução |
|---|---|---|
| `HTTP 401` no Serial | Token da placa diferente do token do backend | Confira `config.local.h` e `dispenser.local.properties` |
| `HTTP 503` no Serial | Integração desabilitada ou token ausente/curto | Confira o diretório de trabalho e o `dispenser.local.properties` |
| Placa não conecta | Wi-Fi, IP, alimentação ou firewall | Confira o IP do computador, a porta 8080 e libere o Java no firewall (rede privada) |
| Nenhum comando no horário | Idoso, container, estoque, relógio ou modo errado | Confira idoso selecionado, container 1 ou 2, estoque, hora do computador, período do tratamento e modo simulação/real |
| Painel pede **conferência** | Queda de energia ou resposta incerta durante o ciclo | Confira o mecanismo e, no Monitor Serial (final de linha "Nova linha"), envie `CONFERIDO` |
| Motores bloqueados / "MAGIC inválido" | Memória (EEPROM) com registro inválido | **Não apague por conta própria.** Leia `LEIA_PRIMEIRO_RECUPERACAO_EEPROM.txt` antes de qualquer ação |
| A placa não liga com os drivers | Pinos D3, D4 ou D8 em nível errado na inicialização | Desconecte os drivers, ligue, e confira os níveis desses pinos |

---

## 11. Antes de publicar: cuidados com segurança

Ao ler o projeto, apareceram pontos que valem ser corrigidos pela equipe:

- **Credenciais dentro do repositório.** O `.zip` no GitHub contém `config.local.h` e
  `dispenser.local.properties`, com o nome e a senha de um Wi-Fi, o IP do computador e o token do
  dispenser. O repositório é público. Troque a senha do Wi-Fi, gere um novo token com o
  `configurar-dispenser.ps1` e **tire esses dois arquivos do pacote** (eles já deveriam ficar fora
  do Git; use só o `config.example.h` como modelo).
- **Senha do MySQL no `application.properties`.** Prefira variáveis de ambiente.
- **Senhas de demonstração conhecidas** (`admin123` etc.). Troque antes de usar de verdade.
- **CORS aberto (`@CrossOrigin("*")`) e rotas de cadastro sem controle completo no servidor.** O próprio
  guia do firmware avisa: **não exponha a porta 8080 na internet**; use só numa rede controlada.
- **Pastas de compilação (`target/`) e `.vscode/` dentro do zip.** Não precisam ir para o GitHub.
- **Estrutura do repositório.** Em vez de um `.zip`, suba as pastas do projeto direto (com um
  `.gitignore`) para ficar fácil de ler e de versionar.
