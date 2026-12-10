Aplicativo SEWOM (Rastreador de Caminhadas e Segurança Feminina)

* **Aluna:** Letícia dos Santos Ramos
* **Matrícula:** [INSIRA SUA MATRÍCULA AQUI]
* **Data de entrega:** 10/12/2026

## 1. Justificativa da Escolha do Tema
A ideia do aplicativo **SEWOM** nasceu de uma experiência real e cotidiana: ao realizar caminhadas com minhas amigas pelas ruas de Fortaleza, já passamos por situações constrangedoras de assédio. Diante dessa realidade, o projeto foi idealizado para que mulheres possam praticar atividades físicas ao ar livre sentindo-se mais seguras e amparadas. Além de monitorar o trajeto e os indicadores da caminhada em tempo real, o aplicativo oferece um botão de emergência (**DENUNCIAR**) com acesso imediato à Central de Atendimento à Mulher (**Ligue 180**).

## 2. Descrição do Funcionamento do Aplicativo
O aplicativo foi desenvolvido em **Kotlin**, com interface construída em **Jetpack Compose**, navegação entre telas com **Navigation Compose**, persistência de dados local com **Room Database** e arquitetura organizada no padrão **MVVM (Model-View-ViewModel)**:

* **Tela 1 — Rastreador de Caminhadas em Tempo Real:**
  * Solicita as permissões de localização em tempo de execução (`ACCESS_FINE_LOCATION` e `ACCESS_COARSE_LOCATION`).
  * Utiliza a API `FusedLocationProviderClient` (Google Play Services) para captar coordenadas geográficas periodicamente durante o percurso.
  * Desenha a trilha percorrida em tempo real na tela (indicando o ponto inicial em verde, o trajeto em vermelho e a posição atual), acompanhada de um contador de tempo e um botão central para **Iniciar** e **Pausar/Finalizar** a atividade.

* **Tela 2 — Resumo da Caminhada, Histórico Local e Denúncia (Ligue 180):**
  * Ao pausar/finalizar o trajeto, os dados da caminhada (Bairro identificado via `Geocoder`, Distância percorrida, Tempo total, Ritmo médio, Elevação e Calorias estimadas) são persistidos localmente no banco de dados **Room** (`CaminhadaEntity` / `CaminhadaDao`).
  * Exibe um card em destaque com os detalhes da última caminhada realizada, além do histórico das atividades anteriores salvas no dispositivo.
  * Disponibiliza o botão **DENUNCIAR**, que aciona uma `Intent` (`Intent.ACTION_DIAL` com `tel:180`) para abrir diretamente o discador nativo do smartphone com o número **180** preenchido, agilizando o pedido de ajuda.

## 3. Planos Futuros (Evolução do Projeto)
Para as próximas versões do **SEWOM**, estão previstas as seguintes melhorias de segurança e monitoramento:
* **Compartilhamento de localização em tempo real com amigas:** permitir que contatos de confiança acompanhem o trajeto da usuária ao vivo durante a caminhada.
* **Registro fotográfico geolocalizado (CameraX):** possibilitar o envio rápido de fotos vinculadas à localização GPS para registrar ocorrências ou pontos de risco no percurso.
