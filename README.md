# dio-lab-azure-ai

# Projeto de Análise de Fala e Linguagem com Azure AI

> ⚠️ **Status do Projeto:**
> Devido ao esgotamento da cota de créditos na minha conta Azure e impossibilidade momentânea de renovação, realizei este desafio focando na **documentação técnica e conceitual**. O fluxo abaixo descreve exatamente as etapas e configurações que defini para a solução, baseando-me no conteúdo apreendido nas aulas.

## 📝 Descrição
Neste laboratório da DIO, projetei uma solução utilizando os Serviços Cognitivos do Azure. O meu foco foi aplicar na prática os conceitos de **Speech Studio** para síntese de voz e **Language Studio** para processamento de linguagem natural, visando entender como essas IAs podem ser integradas em aplicações reais.

## 🚀 Etapas de Desenvolvimento

### 1. Configuração e Recursos
Para iniciar o projeto, defini a arquitetura base no portal do Azure:
* **Criação do Recurso:** Provisionei um recurso unificado de *Azure AI Services* na região *East US* para garantir acesso a todas as funcionalidades.
* **Segurança:** Gerenciei as chaves de acesso (Keys) e o Endpoint, garantindo que a conexão entre a aplicação e o serviço na nuvem fosse segura.

### 2. Implementação com Azure Speech Studio
Meu objetivo aqui foi configurar uma narração humanizada. Para isso:
* **Configuração de Voz:** Selecionei o idioma **Português (Brasil)** e optei pela voz neural **"Francisca"**, que apresenta uma entonação mais natural e menos robótica.
* **Ajustes Finos:** Configurei o *pitch* (tom) e *rate* (velocidade) para que a fala não ficasse monótona.
* **SSML:** Utilizei a linguagem de marcação SSML para adicionar pausas respiratórias estratégicas no texto, tornando a leitura mais fluida.

### 3. Análise com Azure Language Studio
Nesta etapa, simulei o processamento de feedbacks de clientes:
* **Entrada de Dados:** Preparei frases contendo sentimentos mistos, como *"O atendimento foi rápido, mas o preço é alto"*.
* **Mineração de Opinião:** Configurei o serviço para identificar não apenas se a frase era positiva ou negativa, mas para vincular o adjetivo ao substantivo específico (ex: "rápido" -> "atendimento").
* **Resultado:** A estrutura JSON projetada retorna o *Confidence Score* (nível de certeza da IA), permitindo filtrar quais comentários precisam de atenção humana.

## 🧐 Meus Aprendizados
Ao desenhar esta solução, concluí que:
1.  **Produtividade:** O uso dos Studios (Speech e Language) elimina a necessidade de treinar modelos do zero, permitindo focar na regra de negócio.
2.  **Contexto é Rei:** A capacidade da IA de entender o contexto da frase (e não apenas palavras isoladas) é o diferencial para evitar falsos positivos em análises de sentimento.
3.  **Interoperabilidade:** A facilidade de exportar esses resultados via API facilita a integração com qualquer front-end.

## 📂 Organização do Repositório
* `README.md`: Documentação técnica do meu projeto.
* `/inputs`: Arquivos de texto que preparei para os testes.
* `/outputs`: Exemplos dos resultados esperados (JSON e Áudio) da minha configuração.

---
## 🔗 Referências Utilizadas
* [Azure Speech Studio](https://speech.microsoft.com/)
* [Azure Language Studio](https://language.cognitive.azure.com/)
