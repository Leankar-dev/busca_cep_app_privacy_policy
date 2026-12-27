# Política de Privacidade - BuscaCep

## Idiomas / Languages / Idiomas

- [Português (PT-BR)](#portugues)
- [English](#english)
- [Español](#espanol)

---

<a name="portugues"></a>
# Português (PT-BR)

# Política de Privacidade - BuscaCep

**Última atualização:** 27 de dezembro de 2026

**Desenvolvedor:** leankar.dev
**Contato:** [www.leankar.dev](https://www.leankar.dev)
**Aplicativo:** BuscaCep
**Pacote:** dev.leankar.buscaceplas
**Versão:** 0.6.2

---

## 1. Introdução

Esta Política de Privacidade descreve como o aplicativo **BuscaCep** ("nós", "nosso" ou "Aplicativo") coleta, utiliza, armazena e protege as informações dos usuários ("você" ou "usuário"). Nosso compromisso é com a transparência e a proteção da sua privacidade.

Ao utilizar o BuscaCep, você concorda com as práticas descritas nesta política. Caso não concorde com os termos aqui apresentados, recomendamos que não utilize o Aplicativo.

---

## 2. Informações que Coletamos

### 2.1 Dados Pessoais

O BuscaCep **NÃO solicita nem armazena dados que identifiquem você**, incluindo, mas não se limitando a:

- Nome, e-mail ou telefone
- Documentos de identificação (CPF, RG, etc.)
- Dados de localização (GPS)
- Dados biométricos
- Informações de contatos do dispositivo
- Fotos, vídeos ou arquivos do dispositivo
- Identificadores únicos de publicidade

### 2.2 Dados de Uso

O Aplicativo **NÃO coleta dados de uso**, tais como:

- Frequência de uso do aplicativo
- Tempo de permanência em telas
- Eventos de interação (cliques, toques, navegação)
- Dados de sessão

**Sobre as buscas:** O Aplicativo não guarda histórico de buscas. O texto de cada busca é enviado ao ViaCEP apenas para obter o resultado (ver 2.3).

### 2.3 Dados Transmitidos a Terceiros

Durante o funcionamento normal do Aplicativo, os seguintes dados são transmitidos **exclusivamente** para a API pública ViaCEP (`https://viacep.com.br/ws`):

| Tipo de Busca | Dados Transmitidos | Finalidade |
|---|---|---|
| Busca por CEP | Número do CEP (8 dígitos) | Consultar o endereço correspondente |
| Busca por Endereço | UF, cidade e logradouro | Consultar CEPs correspondentes |

**Importante:** CEPs e endereços são informações públicas, e o Aplicativo não os associa à sua identidade. Mesmo assim, evite pesquisar um endereço que você não queira enviar ao ViaCEP. A transmissão é feita exclusivamente via protocolo **HTTPS** (criptografado).

### 2.4 Dados Coletados Automaticamente

O Aplicativo **NÃO coleta automaticamente** nenhum tipo de dado, incluindo:

- Endereço IP (não registrado pelo app; como em qualquer conexão à internet, é visível para o servidor da API ViaCEP, que pode registrá-lo)
- Tipo de dispositivo ou sistema operacional
- Identificadores de dispositivo (IMEI, Android ID, etc.)
- Dados de cookies ou tecnologias de rastreamento
- Dados de diagnóstico ou crash reports

---

## 3. Como Utilizamos as Informações

O BuscaCep utiliza as informações digitadas pelo usuário **unicamente** para:

- **Consultar endereços**: Enviar o CEP ou endereço à API ViaCEP e exibir o resultado na tela
- **Exibir resultados**: Apresentar os dados de endereço retornados pela API ao usuário

**Não utilizamos informações para:**

- Criar perfis de usuário
- Realizar publicidade direcionada
- Enviar notificações push ou e-mails
- Analisar comportamento de uso
- Vender dados ou compartilhá-los com terceiros, além do envio da busca ao ViaCEP (ver 5.1)
- Treinar modelos de inteligência artificial

---

## 4. Armazenamento de Dados

### 4.1 Armazenamento Local

O BuscaCep **NÃO armazena dados localmente** no dispositivo do usuário. Não utilizamos:

- Banco de dados local (SQLite, Hive, Isar, etc.)
- SharedPreferences ou armazenamento chave-valor
- Cache em disco
- Arquivos no sistema de arquivos do dispositivo

### 4.2 Dados em Memória

Os dados de busca e resultados são mantidos **exclusivamente na memória RAM** durante o uso ativo do Aplicativo. Ao fechar o app ou limpar os campos, **todos os dados são descartados imediata e permanentemente**. Trocar de aba de busca mantém, somente em memória, o que foi digitado.

### 4.3 Armazenamento em Servidores

O BuscaCep **NÃO possui servidores próprios** e **NÃO armazena dados em nuvem**. Não utilizamos:

- Firebase, AWS, Azure ou qualquer serviço de nuvem
- Bancos de dados remotos
- Serviços de armazenamento de arquivos

---

## 5. Compartilhamento de Dados com Terceiros

### 5.1 Serviços de Terceiros Utilizados

O Aplicativo utiliza **um único serviço externo**:

| Serviço | Provedor | Finalidade | Dados Compartilhados |
|---|---|---|---|
| API ViaCEP | viacep.com.br | Consulta de CEPs brasileiros | CEP ou endereço digitado |

A API ViaCEP é um serviço **público e gratuito** para consulta de códigos postais. O BuscaCep é um aplicativo independente, sem vínculo com os Correios, o IBGE ou qualquer entidade governamental. Não controlamos como o ViaCEP trata as consultas recebidas nem por quanto tempo as guarda. Para mais informações, consulte [https://viacep.com.br](https://viacep.com.br).

### 5.2 Não Compartilhamos Dados Com

- Redes de publicidade (Google Ads, Facebook Ads, etc.)
- Plataformas de analytics (Google Analytics, Firebase Analytics, etc.)
- Serviços de rastreamento ou remarketing
- Redes sociais
- Corretores de dados (data brokers)
- Quaisquer outros terceiros, além do ViaCEP

---

## 6. Permissões do Dispositivo

### 6.1 Permissões Solicitadas

O BuscaCep solicita **apenas a seguinte permissão**:

| Permissão | Finalidade | Obrigatória |
|---|---|---|
| `INTERNET` | Realizar consultas à API ViaCEP | Sim |

### 6.2 Permissões NÃO Solicitadas

O Aplicativo **NÃO solicita e NÃO acessa**:

- Localização (GPS/rede)
- Câmera
- Microfone
- Contatos
- Armazenamento externo (fotos, arquivos)
- Telefone (chamadas, IMEI)
- SMS
- Calendário
- Sensores corporais
- Bluetooth

---

## 7. Segurança dos Dados

Adotamos as seguintes medidas para proteger as informações transmitidas:

- **Criptografia em trânsito:** Todas as comunicações com a API ViaCEP são realizadas via **HTTPS/TLS**, o que criptografa os dados no caminho entre o aparelho e o servidor do ViaCEP
- **Nenhum armazenamento persistente:** Como não armazenamos dados, não há risco de vazamento de informações armazenadas
- **Código minimalista:** O app utiliza apenas as dependências estritamente necessárias para seu funcionamento, reduzindo a superfície de ataque
- **Sem autenticação:** Como não há sistema de login, não há credenciais que possam ser comprometidas

---

## 8. Privacidade de Crianças

O BuscaCep **NÃO é direcionado a crianças menores de 13 anos** e não coleta intencionalmente informações de crianças. O Aplicativo não pede nome, idade, contato ou qualquer outro dado de identificação.

O Aplicativo está em conformidade com:
- **COPPA** (Children's Online Privacy Protection Act)
- **Artigo 14 da LGPD** (proteção de dados de crianças e adolescentes)

---

## 9. Seus Direitos

Mesmo que o BuscaCep não armazene dados pessoais, reconhecemos seus direitos conforme a legislação aplicável:

### 9.1 Sob a LGPD (Lei Geral de Proteção de Dados - Brasil)

- **Direito de confirmação e acesso:** Você tem o direito de confirmar que não armazenamos seus dados pessoais
- **Direito de eliminação:** Não há dados a eliminar, pois nenhum dado é armazenado por nós
- **Direito de informação:** Esta política detalha todas as práticas de tratamento de dados

### 9.2 Sob o GDPR (Regulamento Geral de Proteção de Dados - UE)

- **Direito de acesso:** Nenhum dado pessoal é armazenado por nós
- **Direito ao esquecimento:** Não aplicável, pois nenhum dado é retido
- **Direito à portabilidade:** Não aplicável

### 9.3 Sob o CCPA (California Consumer Privacy Act - EUA)

- **Direito de saber:** Esta política informa quais dados são enviados ao ViaCEP (ver 2.3)
- **Direito de exclusão:** Não aplicável
- **Direito de não venda:** Nenhum dado é vendido a terceiros

---

## 10. Retenção e Exclusão de Dados

| Aspecto | Detalhe |
|---|---|
| **Período de retenção** | Zero no Aplicativo: os dados existem apenas em memória durante o uso. Não controlamos a retenção no ViaCEP |
| **Exclusão automática** | Ao fechar o app, todos os dados são descartados |
| **Exclusão manual** | Ao limpar os campos, os dados são descartados |
| **Desinstalação** | Ao desinstalar o app, nenhum resíduo de dados permanece no dispositivo |

---

## 11. Links Externos

O Aplicativo contém links para o site do desenvolvedor ([www.leankar.dev](https://www.leankar.dev)) e para o site da API ViaCEP ([viacep.com.br](https://viacep.com.br)). Ao clicar em um deles, você será redirecionado para um site externo que possui sua própria política de privacidade. Não nos responsabilizamos pelas práticas de privacidade de sites externos.

---

## 12. Alterações nesta Política de Privacidade

Podemos atualizar esta Política de Privacidade periodicamente. Quando fizermos alterações significativas:

- A data de "Última atualização" no topo deste documento será modificada
- As alterações entram em vigor imediatamente após a publicação
- Recomendamos que você revise esta política periodicamente

O uso continuado do Aplicativo após quaisquer alterações constitui sua aceitação da política revisada.

---

## 13. Conformidade com Google Play

Esta política foi elaborada em conformidade com as exigências do **Google Play** para publicação de aplicativos, incluindo:

- **Declaração de Segurança de Dados (Data Safety Section):** O BuscaCep declara o envio do texto da busca ao ViaCEP, usado somente para a funcionalidade do app
- **Política de Dados do Usuário:** Cumprimos integralmente a política de dados do usuário do Google Play
- **Transparência:** Todas as práticas de tratamento de dados estão claramente descritas neste documento
- **Criptografia:** Os dados em trânsito são criptografados via HTTPS

### Resumo para a seção Data Safety do Google Play

| Pergunta Google Play | Resposta |
|---|---|
| O app coleta dados do usuário? | Sim: o texto da busca (Histórico de pesquisa no app), somente para a funcionalidade do app |
| O app compartilha dados com terceiros? | Não, pela definição do Google Play: o envio ao ViaCEP é iniciado pelo usuário ao fazer a busca |
| Os dados são criptografados em trânsito? | Sim (HTTPS) |
| O usuário pode solicitar exclusão de dados? | Não: não guardamos dados, então não há o que excluir |
| O app segue a Política de Famílias do Google Play? | Não se aplica: o app não é direcionado a crianças |

---

## 14. Conformidade Legal

O BuscaCep está em conformidade com as seguintes legislações e regulamentações:

- **LGPD** - Lei Geral de Proteção de Dados (Lei n. 13.709/2018 - Brasil)
- **GDPR** - General Data Protection Regulation (Regulamento UE 2016/679)
- **CCPA** - California Consumer Privacy Act (EUA)
- **COPPA** - Children's Online Privacy Protection Act (EUA)
- **Marco Civil da Internet** (Lei n. 12.965/2014 - Brasil)
- **Políticas do Google Play** para desenvolvedores

---

## 15. Contato

Se você tiver dúvidas, preocupações ou solicitações relacionadas a esta Política de Privacidade, entre em contato conosco:

- **Site:** [www.leankar.dev](https://www.leankar.dev)
- **Desenvolvedor:** leankar.dev

Responderemos a sua solicitação no menor prazo possível.

---

*Esta Política de Privacidade se aplica exclusivamente ao aplicativo BuscaCep e não se estende a outros aplicativos, sites ou serviços que possam ser acessados a partir deste.*

---
---

<a name="english"></a>
# English

# Privacy Policy - BuscaCep

**Last updated:** December 27, 2026

**Developer:** leankar.dev
**Contact:** [www.leankar.dev](https://www.leankar.dev)
**Application:** BuscaCep
**Package:** dev.leankar.buscaceplas
**Version:** 0.6.2

---

## 1. Introduction

This Privacy Policy describes how the **BuscaCep** application ("we", "our", or "Application") collects, uses, stores, and protects user information ("you" or "user"). Our commitment is to transparency and the protection of your privacy.

By using BuscaCep, you agree to the practices described in this policy. If you do not agree with the terms presented here, we recommend that you do not use the Application.

---

## 2. Information We Collect

### 2.1 Personal Data

BuscaCep **does NOT request or store data that identifies you**, including but not limited to:

- Name, email, or phone number
- Identification documents (social security number, ID, etc.)
- Location data (GPS)
- Biometric data
- Device contact information
- Photos, videos, or device files
- Unique advertising identifiers

### 2.2 Usage Data

The Application **does NOT collect usage data**, such as:

- Application usage frequency
- Time spent on screens
- Interaction events (clicks, taps, navigation)
- Session data

**About searches:** The Application does not keep a search history. The text of each search is sent to ViaCEP only to obtain the result (see 2.3).

### 2.3 Data Transmitted to Third Parties

During normal operation, the following data is transmitted **exclusively** to the public ViaCEP API (`https://viacep.com.br/ws`):

| Search Type | Data Transmitted | Purpose |
|---|---|---|
| Search by CEP | CEP number (8 digits) | Query the corresponding address |
| Search by Address | State (UF), city, and street | Query corresponding postal codes |

**Important:** Postal codes and addresses are public information, and the Application does not link them to your identity. Even so, avoid searching for an address you do not want to send to ViaCEP. Transmission is done exclusively via the **HTTPS** protocol (encrypted).

### 2.4 Automatically Collected Data

The Application **does NOT automatically collect** any type of data, including:

- IP address (not recorded by the app; as with any internet connection, it is visible to the ViaCEP API server, which may record it)
- Device type or operating system
- Device identifiers (IMEI, Android ID, etc.)
- Cookie data or tracking technologies
- Diagnostic data or crash reports

---

## 3. How We Use Information

BuscaCep uses information entered by the user **solely** to:

- **Query addresses**: Send the postal code or address to the ViaCEP API and display the result on screen
- **Display results**: Present the address data returned by the API to the user

**We do NOT use information to:**

- Create user profiles
- Conduct targeted advertising
- Send push notifications or emails
- Analyze usage behavior
- Sell data or share it with third parties, other than sending the search to ViaCEP (see 5.1)
- Train artificial intelligence models

---

## 4. Data Storage

### 4.1 Local Storage

BuscaCep **does NOT store data locally** on the user's device. We do not use:

- Local databases (SQLite, Hive, Isar, etc.)
- SharedPreferences or key-value storage
- Disk cache
- Files on the device's file system

### 4.2 In-Memory Data

Search data and results are kept **exclusively in RAM** during active use of the Application. When closing the app or clearing fields, **all data is immediately and permanently discarded**. Switching search tabs keeps what was typed, in memory only.

### 4.3 Server Storage

BuscaCep **does NOT have its own servers** and **does NOT store data in the cloud**. We do not use:

- Firebase, AWS, Azure, or any cloud service
- Remote databases
- File storage services

---

## 5. Data Sharing with Third Parties

### 5.1 Third-Party Services Used

The Application uses **a single external service**:

| Service | Provider | Purpose | Shared Data |
|---|---|---|---|
| ViaCEP API | viacep.com.br | Brazilian postal code queries | Entered postal code or address |

The ViaCEP API is a **free and public** service for Brazilian postal code queries. BuscaCep is an independent application, with no affiliation with Correios, IBGE, or any government entity. We do not control how ViaCEP handles the queries it receives or how long it keeps them. For more information, visit [https://viacep.com.br](https://viacep.com.br).

### 5.2 We Do NOT Share Data With

- Advertising networks (Google Ads, Facebook Ads, etc.)
- Analytics platforms (Google Analytics, Firebase Analytics, etc.)
- Tracking or remarketing services
- Social networks
- Data brokers
- Any other third parties, except ViaCEP

---

## 6. Device Permissions

### 6.1 Requested Permissions

BuscaCep requests **only the following permission**:

| Permission | Purpose | Required |
|---|---|---|
| `INTERNET` | Make queries to the ViaCEP API | Yes |

### 6.2 Permissions NOT Requested

The Application **does NOT request and does NOT access**:

- Location (GPS/network)
- Camera
- Microphone
- Contacts
- External storage (photos, files)
- Phone (calls, IMEI)
- SMS
- Calendar
- Body sensors
- Bluetooth

---

## 7. Data Security

We adopt the following measures to protect transmitted information:

- **Encryption in transit:** All communications with the ViaCEP API are made via **HTTPS/TLS**, which encrypts the data on its way between the device and the ViaCEP server
- **No persistent storage:** Since we do not store data, there is no risk of stored information leakage
- **Minimalist code:** The app uses only the strictly necessary dependencies for its operation, reducing the attack surface
- **No authentication:** Since there is no login system, there are no credentials that can be compromised

---

## 8. Children's Privacy

BuscaCep **is NOT directed at children under 13 years of age** and does not intentionally collect information from children. The Application does not ask for name, age, contact details, or any other identifying data.

The Application complies with:
- **COPPA** (Children's Online Privacy Protection Act)
- **Article 14 of the LGPD** (protection of children's and adolescents' data)

---

## 9. Your Rights

Even though BuscaCep does not store personal data, we recognize your rights under applicable legislation:

### 9.1 Under the LGPD (General Data Protection Law - Brazil)

- **Right of confirmation and access:** You have the right to confirm that we do not store your personal data
- **Right of deletion:** There is no data to delete, as we do not store any data
- **Right to information:** This policy details all data processing practices

### 9.2 Under the GDPR (General Data Protection Regulation - EU)

- **Right of access:** No personal data is stored by us
- **Right to be forgotten:** Not applicable, as no data is retained
- **Right to portability:** Not applicable

### 9.3 Under the CCPA (California Consumer Privacy Act - USA)

- **Right to know:** This policy states which data is sent to ViaCEP (see 2.3)
- **Right to deletion:** Not applicable
- **Right to opt-out of sale:** No data is sold to third parties

---

## 10. Data Retention and Deletion

| Aspect | Detail |
|---|---|
| **Retention period** | Zero in the Application: data exists only in memory during use. We do not control retention at ViaCEP |
| **Automatic deletion** | When closing the app, all data is discarded |
| **Manual deletion** | When clearing fields, data is discarded |
| **Uninstallation** | When uninstalling the app, no data residue remains on the device |

---

## 11. External Links

The Application contains links to the developer's website ([www.leankar.dev](https://www.leankar.dev)) and to the ViaCEP API website ([viacep.com.br](https://viacep.com.br)). By clicking either of them, you will be redirected to an external website that has its own privacy policy. We are not responsible for the privacy practices of external websites.

---

## 12. Changes to This Privacy Policy

We may update this Privacy Policy periodically. When we make significant changes:

- The "Last updated" date at the top of this document will be modified
- Changes take effect immediately upon publication
- We recommend that you review this policy periodically

Continued use of the Application after any changes constitutes your acceptance of the revised policy.

---

## 13. Google Play Compliance

This policy was prepared in compliance with **Google Play** requirements for app publishing, including:

- **Data Safety Section:** BuscaCep declares that the search text is sent to ViaCEP, used only for app functionality
- **User Data Policy:** We fully comply with Google Play's user data policy
- **Transparency:** All data processing practices are clearly described in this document
- **Encryption:** Data in transit is encrypted via HTTPS

### Summary for Google Play Data Safety Section

| Google Play Question | Answer |
|---|---|
| Does the app collect user data? | Yes: the search text (In-app search history), for app functionality only |
| Does the app share data with third parties? | No, under Google Play's definition: the transfer to ViaCEP is initiated by the user when searching |
| Is data encrypted in transit? | Yes (HTTPS) |
| Can the user request data deletion? | No: we do not keep data, so there is nothing to delete |
| Does the app follow Google Play's Families Policy? | Not applicable: the app is not directed at children |

---

## 14. Legal Compliance

BuscaCep complies with the following laws and regulations:

- **LGPD** - Lei Geral de Proteção de Dados (Law No. 13,709/2018 - Brazil)
- **GDPR** - General Data Protection Regulation (EU Regulation 2016/679)
- **CCPA** - California Consumer Privacy Act (USA)
- **COPPA** - Children's Online Privacy Protection Act (USA)
- **Marco Civil da Internet** (Law No. 12,965/2014 - Brazil)
- **Google Play** Developer Policies

---

## 15. Contact

If you have questions, concerns, or requests related to this Privacy Policy, please contact us:

- **Website:** [www.leankar.dev](https://www.leankar.dev)
- **Developer:** leankar.dev

We will respond to your request as soon as possible.

---

*This Privacy Policy applies exclusively to the BuscaCep application and does not extend to other applications, websites, or services that may be accessed from it.*

---
---

<a name="espanol"></a>
# Español

# Política de Privacidad - BuscaCep

**Última actualización:** 27 de diciembre de 2026

**Desarrollador:** leankar.dev
**Contacto:** [www.leankar.dev](https://www.leankar.dev)
**Aplicación:** BuscaCep
**Paquete:** dev.leankar.buscaceplas
**Versión:** 0.6.2

---

## 1. Introducción

Esta Política de Privacidad describe cómo la aplicación **BuscaCep** ("nosotros", "nuestro" o "Aplicación") recopila, utiliza, almacena y protege la información de los usuarios ("usted" o "usuario"). Nuestro compromiso es con la transparencia y la protección de su privacidad.

Al utilizar BuscaCep, usted acepta las prácticas descritas en esta política. Si no está de acuerdo con los términos aquí presentados, le recomendamos que no utilice la Aplicación.

---

## 2. Información que Recopilamos

### 2.1 Datos Personales

BuscaCep **NO solicita ni almacena datos que lo identifiquen**, incluyendo, pero no limitándose a:

- Nombre, correo electrónico o teléfono
- Documentos de identificación (número de seguro social, DNI, etc.)
- Datos de ubicación (GPS)
- Datos biométricos
- Información de contactos del dispositivo
- Fotos, videos o archivos del dispositivo
- Identificadores únicos de publicidad

### 2.2 Datos de Uso

La Aplicación **NO recopila datos de uso**, tales como:

- Frecuencia de uso de la aplicación
- Tiempo de permanencia en pantallas
- Eventos de interacción (clics, toques, navegación)
- Datos de sesión

**Sobre las búsquedas:** La Aplicación no guarda un historial de búsquedas. El texto de cada búsqueda se envía a ViaCEP solo para obtener el resultado (ver 2.3).

### 2.3 Datos Transmitidos a Terceros

Durante el funcionamiento normal de la Aplicación, los siguientes datos se transmiten **exclusivamente** a la API pública ViaCEP (`https://viacep.com.br/ws`):

| Tipo de Búsqueda | Datos Transmitidos | Finalidad |
|---|---|---|
| Búsqueda por CEP | Número del CEP (8 dígitos) | Consultar la dirección correspondiente |
| Búsqueda por Dirección | Estado (UF), ciudad y calle | Consultar códigos postales correspondientes |

**Importante:** Los códigos postales y las direcciones son información pública, y la Aplicación no los asocia a su identidad. Aun así, evite buscar una dirección que no quiera enviar a ViaCEP. La transmisión se realiza exclusivamente vía protocolo **HTTPS** (encriptado).

### 2.4 Datos Recopilados Automáticamente

La Aplicación **NO recopila automáticamente** ningún tipo de dato, incluyendo:

- Dirección IP (no registrada por la app; como en cualquier conexión a internet, es visible para el servidor de la API ViaCEP, que puede registrarla)
- Tipo de dispositivo o sistema operativo
- Identificadores de dispositivo (IMEI, Android ID, etc.)
- Datos de cookies o tecnologías de rastreo
- Datos de diagnóstico o reportes de errores

---

## 3. Cómo Utilizamos la Información

BuscaCep utiliza la información ingresada por el usuario **únicamente** para:

- **Consultar direcciones**: Enviar el código postal o dirección a la API ViaCEP y mostrar el resultado en pantalla
- **Mostrar resultados**: Presentar los datos de dirección devueltos por la API al usuario

**NO utilizamos la información para:**

- Crear perfiles de usuario
- Realizar publicidad dirigida
- Enviar notificaciones push o correos electrónicos
- Analizar comportamiento de uso
- Vender datos o compartirlos con terceros, aparte del envío de la búsqueda a ViaCEP (ver 5.1)
- Entrenar modelos de inteligencia artificial

---

## 4. Almacenamiento de Datos

### 4.1 Almacenamiento Local

BuscaCep **NO almacena datos localmente** en el dispositivo del usuario. No utilizamos:

- Bases de datos locales (SQLite, Hive, Isar, etc.)
- SharedPreferences o almacenamiento clave-valor
- Caché en disco
- Archivos en el sistema de archivos del dispositivo

### 4.2 Datos en Memoria

Los datos de búsqueda y resultados se mantienen **exclusivamente en la memoria RAM** durante el uso activo de la Aplicación. Al cerrar la app o limpiar los campos, **todos los datos se descartan inmediata y permanentemente**. Cambiar de pestaña de búsqueda mantiene, solo en memoria, lo que se escribió.

### 4.3 Almacenamiento en Servidores

BuscaCep **NO posee servidores propios** y **NO almacena datos en la nube**. No utilizamos:

- Firebase, AWS, Azure o cualquier servicio en la nube
- Bases de datos remotas
- Servicios de almacenamiento de archivos

---

## 5. Compartir Datos con Terceros

### 5.1 Servicios de Terceros Utilizados

La Aplicación utiliza **un único servicio externo**:

| Servicio | Proveedor | Finalidad | Datos Compartidos |
|---|---|---|---|
| API ViaCEP | viacep.com.br | Consulta de códigos postales brasileños | Código postal o dirección ingresada |

La API ViaCEP es un servicio **público y gratuito** para consulta de códigos postales brasileños. BuscaCep es una aplicación independiente, sin vínculo con Correios, IBGE ni ninguna entidad gubernamental. No controlamos cómo ViaCEP trata las consultas recibidas ni por cuánto tiempo las guarda. Para más información, consulte [https://viacep.com.br](https://viacep.com.br).

### 5.2 NO Compartimos Datos Con

- Redes de publicidad (Google Ads, Facebook Ads, etc.)
- Plataformas de analytics (Google Analytics, Firebase Analytics, etc.)
- Servicios de rastreo o remarketing
- Redes sociales
- Corredores de datos (data brokers)
- Cualquier otro tercero, aparte de ViaCEP

---

## 6. Permisos del Dispositivo

### 6.1 Permisos Solicitados

BuscaCep solicita **únicamente el siguiente permiso**:

| Permiso | Finalidad | Obligatorio |
|---|---|---|
| `INTERNET` | Realizar consultas a la API ViaCEP | Sí |

### 6.2 Permisos NO Solicitados

La Aplicación **NO solicita y NO accede a**:

- Ubicación (GPS/red)
- Cámara
- Micrófono
- Contactos
- Almacenamiento externo (fotos, archivos)
- Teléfono (llamadas, IMEI)
- SMS
- Calendario
- Sensores corporales
- Bluetooth

---

## 7. Seguridad de los Datos

Adoptamos las siguientes medidas para proteger la información transmitida:

- **Encriptación en tránsito:** Todas las comunicaciones con la API ViaCEP se realizan vía **HTTPS/TLS**, lo que cifra los datos en el trayecto entre el dispositivo y el servidor de ViaCEP
- **Sin almacenamiento persistente:** Como no almacenamos datos, no hay riesgo de filtración de información almacenada
- **Código minimalista:** La app utiliza solo las dependencias estrictamente necesarias para su funcionamiento, reduciendo la superficie de ataque
- **Sin autenticación:** Como no hay sistema de inicio de sesión, no hay credenciales que puedan ser comprometidas

---

## 8. Privacidad de los Niños

BuscaCep **NO está dirigido a niños menores de 13 años** y no recopila intencionalmente información de niños. La Aplicación no pide nombre, edad, contacto ni ningún otro dato de identificación.

La Aplicación cumple con:
- **COPPA** (Children's Online Privacy Protection Act)
- **Artículo 14 de la LGPD** (protección de datos de niños y adolescentes)

---

## 9. Sus Derechos

Aunque BuscaCep no almacena datos personales, reconocemos sus derechos conforme a la legislación aplicable:

### 9.1 Bajo la LGPD (Ley General de Protección de Datos - Brasil)

- **Derecho de confirmación y acceso:** Usted tiene derecho a confirmar que no almacenamos sus datos personales
- **Derecho de eliminación:** No hay datos que eliminar, ya que no almacenamos ningún dato
- **Derecho a la información:** Esta política detalla todas las prácticas de tratamiento de datos

### 9.2 Bajo el GDPR (Reglamento General de Protección de Datos - UE)

- **Derecho de acceso:** No almacenamos ningún dato personal
- **Derecho al olvido:** No aplicable, ya que ningún dato es retenido
- **Derecho a la portabilidad:** No aplicable

### 9.3 Bajo la CCPA (California Consumer Privacy Act - EE.UU.)

- **Derecho a saber:** Esta política informa qué datos se envían a ViaCEP (ver 2.3)
- **Derecho de eliminación:** No aplicable
- **Derecho a la no venta:** Ningún dato se vende a terceros

---

## 10. Retención y Eliminación de Datos

| Aspecto | Detalle |
|---|---|
| **Periodo de retención** | Cero en la Aplicación: los datos existen solo en memoria durante el uso. No controlamos la retención en ViaCEP |
| **Eliminación automática** | Al cerrar la app, todos los datos se descartan |
| **Eliminación manual** | Al limpiar los campos, los datos se descartan |
| **Desinstalación** | Al desinstalar la app, ningún residuo de datos permanece en el dispositivo |

---

## 11. Enlaces Externos

La Aplicación contiene enlaces al sitio web del desarrollador ([www.leankar.dev](https://www.leankar.dev)) y al sitio de la API ViaCEP ([viacep.com.br](https://viacep.com.br)). Al hacer clic en uno de ellos, será redirigido a un sitio web externo que tiene su propia política de privacidad. No nos responsabilizamos por las prácticas de privacidad de sitios web externos.

---

## 12. Cambios en esta Política de Privacidad

Podemos actualizar esta Política de Privacidad periódicamente. Cuando realicemos cambios significativos:

- La fecha de "Última actualización" en la parte superior de este documento será modificada
- Los cambios entran en vigor inmediatamente después de la publicación
- Recomendamos que revise esta política periódicamente

El uso continuado de la Aplicación después de cualquier cambio constituye su aceptación de la política revisada.

---

## 13. Cumplimiento con Google Play

Esta política fue elaborada en cumplimiento con los requisitos de **Google Play** para la publicación de aplicaciones, incluyendo:

- **Sección de Seguridad de Datos (Data Safety Section):** BuscaCep declara el envío del texto de la búsqueda a ViaCEP, usado solo para la funcionalidad de la app
- **Política de Datos del Usuario:** Cumplimos íntegramente con la política de datos del usuario de Google Play
- **Transparencia:** Todas las prácticas de tratamiento de datos están claramente descritas en este documento
- **Encriptación:** Los datos en tránsito están encriptados vía HTTPS

### Resumen para la sección Data Safety de Google Play

| Pregunta Google Play | Respuesta |
|---|---|
| ¿La app recopila datos del usuario? | Sí: el texto de la búsqueda (Historial de búsqueda en la app), solo para la funcionalidad de la app |
| ¿La app comparte datos con terceros? | No, según la definición de Google Play: el envío a ViaCEP lo inicia el usuario al hacer la búsqueda |
| ¿Los datos están encriptados en tránsito? | Sí (HTTPS) |
| ¿El usuario puede solicitar eliminación de datos? | No: no guardamos datos, por lo que no hay nada que eliminar |
| ¿La app sigue la Política de Familias de Google Play? | No se aplica: la app no está dirigida a niños |

---

## 14. Cumplimiento Legal

BuscaCep cumple con las siguientes leyes y regulaciones:

- **LGPD** - Lei Geral de Proteção de Dados (Ley No. 13.709/2018 - Brasil)
- **GDPR** - General Data Protection Regulation (Reglamento UE 2016/679)
- **CCPA** - California Consumer Privacy Act (EE.UU.)
- **COPPA** - Children's Online Privacy Protection Act (EE.UU.)
- **Marco Civil da Internet** (Ley No. 12.965/2014 - Brasil)
- **Políticas de Google Play** para desarrolladores

---

## 15. Contacto

Si tiene preguntas, inquietudes o solicitudes relacionadas con esta Política de Privacidad, contáctenos:

- **Sitio web:** [www.leankar.dev](https://www.leankar.dev)
- **Desarrollador:** leankar.dev

Responderemos a su solicitud en el menor plazo posible.

---

*Esta Política de Privacidad se aplica exclusivamente a la aplicación BuscaCep y no se extiende a otras aplicaciones, sitios web o servicios que puedan ser accedidos desde ella.*
