## Bootcamp da DIO: Randstad – Análise de Dados

###### Desafio de Projeto: Análise de Sentimentos com Language Studio no Azure AI.​

## Contexto e objetivo

Este repositório documenta uma experiência empírica de análise de linguagem aplicada a reviews de hotel usando como referência um dataset público e as capacidades do Azure Language e Azure Speech, sem execução completa de recursos pagos e sem imagens, com foco em compreensão conceitual e documentação reprodutível em alto nível. O objetivo é demonstrar como estruturar um fluxo de análise de sentimento, extração de frases‑chave e, conceitualmente, transcrição de áudio para texto, indicando quando cada serviço faz mais sentido no cenário de atendimento de hotelaria.[](https://www.kaggle.com/datasets/harmanpreet93/hotelreviews)​​

## Escopo e limitações

- Sem imagens e sem provisionamento prolongado para evitar consumo de créditos; a entrega é orientada a estudo, documentação e comparação prática, alinhada ao desafio.​

- Uso do dataset público de hotelaria apenas como base conceitual para exemplificar tarefas do Language Studio e um blueprint de transcrição com Speech Studio, sem necessidade de processar grandes volumes.[](https://azure.microsoft.com/en-us/pricing/details/cognitive-services/language-service/)​

## Dados

- Dataset: “Hotel Reviews” (Kaggle), contendo avaliações textuais ricas para análise de polaridade e temas, representando aspectos como limpeza, atendimento, quarto, localização e ruído.[](https://www.kaggle.com/datasets/harmanpreet93/hotelreviews)​

- Amostragem sugerida: 100 reviews para um exercício conceitual que permita observar distribuição de sentimento e principais tópicos sem custos operacionais elevados.[](https://www.kaggle.com/datasets/harmanpreet93/hotelreviews)​

## Tarefas no Azure Language Studio

- Sentimento e opiniões: obter polaridade global e por frase para priorizar temas críticos em atendimento, como reclamações sobre barulho versus elogios à localização.[](https://azure.microsoft.com/en-us/pricing/details/cognitive-services/language-service/)​

- Extração de frases‑chave: identificar tópicos recorrentes que ajudem a orientar planos de ação (ex.: “limpeza”, “check‑in”, “café da manhã”), compondo um quadro de melhorias.[](https://azure.microsoft.com/en-us/pricing/details/cognitive-services/language-service/)​

- Sumarização extrativa (opcional): condensar reviews longos em notas de ticket com as ideias centrais para acelerar a triagem e o registro em ferramentas de suporte.[](https://azure.microsoft.com/en-us/pricing/details/cognitive-services/language-service/)​

## Blueprint com Azure Speech Studio (conceitual)

- Transcrição de voz para texto: transformar mensagens de voz de hóspedes em texto para posterior análise de sentimento e extração de frases‑chave no Language Studio, criando um fluxo voz→texto→insight para canais telefônicos.[](https://learn.microsoft.com/pt-br/azure/ai-services/speech-service/speech-studio-overview)​

- Decisão de uso: avaliar volume mensal de áudio e valor do insight gerado antes de incluir STT no pipeline, já que serviços de fala são tipicamente dimensionados por tempo de áudio processado.[](https://learn.microsoft.com/pt-br/azure/ai-services/speech-service/speech-studio-overview)​

## Como reproduzir (conceitual, sem custos)

1. Selecionar uma amostra de ~100 reviews do dataset e padronizar a coluna de texto (ex.: “review_text”) para entrada no Language Studio, mantendo a língua predominante configurada corretamente.[](https://www.kaggle.com/datasets/harmanpreet93/hotelreviews)​

2. No Language Studio, executar “Analyze sentiment and opinions” e “Extract key phrases” sobre o lote amostral, registrando parâmetros e observações relevantes (ex.: idioma e granularidade de opiniões).[](https://azure.microsoft.com/en-us/pricing/details/cognitive-services/language-service/)​

3. Opcional: definir um fluxo hipotético no Speech Studio para transcrever chamadas curtas e, em seguida, enviar os textos resultantes ao Language Studio, descrevendo o desenho arquitetural sem executar cargas prolongadas.[](https://learn.microsoft.com/pt-br/azure/ai-services/speech-service/speech-studio-overview)​

## Métricas sugeridas

- Cobertura: proporção de reviews por polaridade (positivo/negativo/neutro) e variedade de tópicos extraídos, útil para priorização de ações de CX.[](https://www.kaggle.com/datasets/harmanpreet93/hotelreviews)​

- Utilidade: quão bem as frases‑chave e a sumarização suportam a criação de “notas de ticket” e a triagem por filas e SLAs no contexto de hotelaria.[](https://azure.microsoft.com/en-us/pricing/details/cognitive-services/language-service/)​

## Quando usar Language vs Speech

- Language Studio: preferível quando a entrada é texto (reviews, e‑mails, chat) e deseja‑se sentimento, frases‑chave e sumarização com baixa fricção operacional e latência previsível.[](https://azure.microsoft.com/en-us/pricing/details/cognitive-services/language-service/)​

- Speech Studio: ideal quando existe canal de voz relevante (ligações/mensagens de voz) e há valor de negócio em transcrever conversas para posterior análise textual e insights de atendimento.[](https://learn.microsoft.com/pt-br/azure/ai-services/speech-service/speech-studio-overview)​

## Decisões e trade‑offs

- Iniciar com Language para textos estáticos (reviews) por menor esforço e previsibilidade, adicionando Speech quando houver escala e benefício mensurável na transcrição de voz.[](https://learn.microsoft.com/pt-br/azure/ai-services/speech-service/speech-studio-overview)​

- Manter o escopo dentro de amostras pequenas para demonstrar compreensão e reduzir custos, priorizando documentação clara e resultados interpretáveis para avaliadores.​

## Fontes essenciais

- Dataset: “Hotel Reviews (Kaggle)”.[](https://www.kaggle.com/datasets/harmanpreet93/hotelreviews)​

- Serviço: Azure Language Studio (análise de texto).[](https://azure.microsoft.com/en-us/pricing/details/cognitive-services/language-service/)​

- Serviço: Azure Speech Studio (transcrição de fala).[](https://learn.microsoft.com/pt-br/azure/ai-services/speech-service/speech-studio-overview)​
