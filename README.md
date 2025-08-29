# Conceitos de Nuvem

## 1. Tipos de Serviço

A computação em nuvem pode ser dividida em diferentes modelos de serviço, cada um com níveis distintos de controle, flexibilidade e responsabilidades:

- **IaaS (Infrastructure as a Service)**  
  Fornece recursos de infraestrutura como máquinas virtuais, redes, armazenamento e sistemas operacionais sob demanda.  
  É o modelo que oferece maior flexibilidade, permitindo ao usuário configurar praticamente todo o ambiente, como faria em um datacenter físico.  

- **PaaS (Platform as a Service)**  
  Oferece um ambiente de desenvolvimento e implantação pronto, no qual os desenvolvedores podem criar, testar e executar aplicações sem se preocupar com a infraestrutura subjacente.  
  O provedor cuida da parte de sistema operacional, banco de dados, balanceamento de carga e escalabilidade, enquanto o usuário foca apenas no código da aplicação.  

- **SaaS (Software as a Service)**  
  Entrega aplicações completas diretamente pela internet, acessíveis via navegador ou aplicativo, sem a necessidade de instalação ou manutenção pelo usuário.  
  O provedor é responsável por toda a gestão — desde a infraestrutura até a aplicação em si.  

---

## 2. Modelo de Responsabilidade Compartilhada

Na nuvem, a **segurança e a gestão dos recursos** não são de responsabilidade exclusiva do cliente nem apenas do provedor. Em vez disso, segue-se um **modelo de responsabilidade compartilhada**, no qual cada parte assume papéis específicos.

- **Responsabilidades do Provedor de Nuvem**  
  - Garantir a segurança física dos datacenters.  
  - Manter e atualizar a infraestrutura de hardware.  
  - Gerenciar a rede global, o armazenamento físico e os serviços básicos.  
  - Fornecer recursos de segurança, como criptografia, firewalls e monitoramento.  

- **Responsabilidades do Cliente**  
  - Configurar corretamente os serviços utilizados (por exemplo, regras de firewall, permissões de acesso e políticas de backup).  
  - Proteger credenciais de acesso e identidades de usuários.  
  - Garantir a conformidade com normas regulatórias aplicáveis ao negócio.  
  - Administrar e proteger os dados e aplicações hospedados na nuvem.  

Esse modelo varia de acordo com o tipo de serviço (IaaS, PaaS ou SaaS):  
- No **IaaS**, o cliente possui mais controle e, portanto, mais responsabilidades (como gerenciar sistemas operacionais e aplicações).  
- No **PaaS**, o provedor assume parte maior da gestão, restando ao cliente focar na aplicação e nos dados.  
- No **SaaS**, o provedor é responsável por quase tudo, cabendo ao cliente apenas gerenciar o uso do software e as informações inseridas nele.  

---

## 3. Lab - Configurando Instâncias

### Como criar uma máquina virtual
O lab é iniciado escolhendo uma imagem, neste caso: **"Windows Server 2019 Datacenter - x64 Gen2"**.  
Como somos nós que escolhemos a imagem, fica sob nossa responsabilidade tudo o que será configurado.  

É possível adicionar **discos adicionais** à VM, além dos discos padrões.  

Na parte de **Rede**, podemos criar novas redes virtuais, configurar endereçamento e adicionar IPs públicos à VM.  

Em **Gerenciamento**, definimos se haverá proteção, como funcionará a conexão, se será habilitado o desligamento automático, entre outras opções.  

### Configurando banco de dados SQL
Na sequência, configuramos um **banco de dados SQL**, onde podemos:  
- Criar um novo banco de dados.  
- Definir o nome, servidor e localização.  
- Escolher o tipo de autenticação.  

Com isso, já temos o banco de dados criado.  

