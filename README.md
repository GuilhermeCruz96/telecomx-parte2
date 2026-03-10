Relatório Estratégico de Previsão de Churn
1. Pré-processamento e Análise de Desequilíbrio:
A base de dados indicou um desequilíbrio na variável alvo, com uma maioria de clientes ativos em relação aos evadidos (aproximadamente 73% vs 27%). Isso significa que as métricas de Acurácia podem ser enganosas, exigindo foco especial no Recall e no F1-Score para garantir que o modelo seja capaz de identificar corretamente as minorias (os clientes que de fato cancelam). Variáveis textuais foram codificadas em formato numérico e, para algoritmos sensíveis à distância, os dados de faturamento e tempo de contrato foram normalizados para a mesma escala.

2. Avaliação e Comparação dos Modelos
Foram construídos dois modelos preditivos:

Regressão Logística: Apresentou um excelente equilíbrio. Conseguiu um Recall (capacidade de detectar quem vai cancelar) muito competitivo. Por ser mais simples, não apresentou sinais de overfitting, generalizando bem para os dados de teste.

Random Forest: Teve uma acurácia global ligeiramente superior. No entanto, em modelos de árvore sem limite rigoroso de profundidade, há uma tendência a overfitting (o modelo decora os dados de treino e erra um pouco mais no teste). Ao limitar o max_depth=10, controlamos a complexidade do modelo, tornando-o capaz de generalizar as tendências sem criar regras muito específicas (underfitting) ou decorar os dados de treino (overfitting).

Para o cenário de negócios, a Regressão Logística mostrou-se extremamente útil por sua interpretabilidade direta (sabemos exatamente quanto cada variável empurra o cliente para o cancelamento), enquanto o Random Forest capturou interações complexas entre faturamento e serviços extras.

3. Fatores que Mais Influenciam a Evasão
A extração de importância dos modelos confirmou insights valiosos:

Tempo de Contrato (Meses_Contrato): É a variável com maior peso de retenção. Em ambos os modelos, quanto maior o tempo de vida do cliente na empresa, menor a chance de evasão.

Tipo de Contrato (Mensal): Na Regressão Logística, a variável Tipo_Contrato_Mensal possui o maior coeficiente positivo. Isso indica que não ter uma fidelidade amarrada a longo prazo é o gatilho principal para a saída.

Contas Diárias / Faturamento Mensal: Clientes com altos custos percebidos (alta conta diária) possuem maior tendência de churn, especialmente quando cruzados com o uso de fibra óptica (que tende a ser o serviço mais caro).

4. Recomendações Estratégicas de Retenção
Com base no comportamento preditivo dos modelos, propomos as seguintes ações de negócios:

Ação Preventiva Focada em Novos Clientes: Como o tempo de contrato é vital, o time de sucesso do cliente (Customer Success) deve focar em campanhas de "Adoção" nos 3 primeiros meses. Garantir que o cliente utilize o serviço sem problemas nesse período crítico reduz drasticamente a chance de evasão predita pelo modelo.

Campanha de Migração de Contrato: O modelo provou que contratos mensais são tóxicos para a retenção. Sugere-se criar uma campanha oferecendo upgrade de serviços (como adição de canais ou mais velocidade) gratuitamente por 3 meses, condicionado à assinatura de um contrato de fidelidade de 1 ou 2 anos.

Integração do Modelo ao CRM: O modelo treinado deve ser integrado ao sistema da Telecom X. Diariamente, ele pode pontuar os clientes (Score de Churn). Aqueles classificados pelo algoritmo como "1" (Alta chance de Evasão) devem receber uma ligação proativa do setor de retenção antes que manifestem o desejo de cancelar.
