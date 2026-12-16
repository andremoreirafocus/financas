# Consistência do Projeto Aplicado — PowerPoint v28

A auditoria cruzou os **652 valores** registrados entre o PowerPoint v28 e a planilha v7. Com as datas usadas nessa versão, o recálculo confirmou **R$ 0,61 milhão de VPL dos oito anos operacionais** e **R$ 32,01 milhões de VPL total com perpetuidade**. Esses valores são referências da v28. Os resultados precisam ser recalculados após a correção das datas do fluxo de caixa. A dívida Price, a composição do valor terminal e os saldos do pro forma conciliam na v28. [PowerPoint v28](Projeto_Aplicado_Ourofino/Ourofino_Projeto_Aplicado_v28.pptx) · [Planilha v7](Projeto_Aplicado_Ourofino/Ourofino_Modelo_Expansao_Argentina_v7.xlsx) · [Conferência v28](Projeto_Aplicado_Ourofino/Conferencia_PPTX_XLSX_v28.csv)

## Pontos identificados

1. **TIR conservadora — aba Retorno, células D16 e D19.** O recálculo independente confirmou TIR de **−13,86%** em oito anos e **−53,36%** em cinco anos. As fórmulas XIRR partem de +10% e exibem “Sem TIR” quando ocorre um erro. O teste iterativo independente divergiu desse palpite inicial nos dois casos. Isso indica risco de divergência após o recálculo no Excel. [Documentação da função XIRR](https://support.microsoft.com/en-gb/excel/functions/xirr-function?nochrome=true)
2. **Tesouraria mensal.** O intervalo da aba termina no mês 108. O encerramento do fluxo deve acompanhar o cronograma do projeto e o vencimento da última parcela de financiamento.
3. **Perpetuidade — capacidade no cenário otimista.** Com crescimento real de 0%, a receita terminal coincide com o teto de **R$ 145,35 milhões anuais**. Se o crescimento real for alterado para 2%, a receita otimista do ano 9 sobe para **R$ 148,26 milhões** na fórmula atual, acima da capacidade projetada.
4. **Slides 18 a 20 — leitura da coluna inicial do pro forma.** O cabeçalho “Ano 0” sugere um exercício consolidado. A coluna registra o impacto pontual do mês zero. A receita de R$ 0 na DRE representa a ausência de faturamento incremental na data inicial.
5. **Datas dos pagamentos e recebimentos na avaliação.** A v28 concentra o CAPEX e a preparação no mês zero e desconta o caixa de cada ano comercial como se entrasse integralmente no fim do ano. O primeiro total é lançado no mês 24. Esse cálculo desloca no tempo fluxos que ocorrem durante a implantação e a operação.

## Soluções sugeridas

1. **Tornar a TIR reproduzível no Excel.** Usar palpites adequados às taxas estimadas dos cenários conservadores. Após a atualização das datas, conferir se o VPL calculado à TIR fica próximo de zero e se as taxas do Excel coincidem com as dos slides 14 e 22.
2. **Vincular a tesouraria ao fim do cronograma.** Incluir todos os meses até o último fluxo operacional ou pagamento de dívida, o que ocorrer por último. Conferir a conciliação entre os saldos mensais e os totais apresentados por ano.
3. **Vincular o crescimento terminal à capacidade sustentada.** Para a linha com capacidade fixa, manter 0% como hipótese do cenário otimista já saturado e adicionar uma validação que sinalize crescimento incompatível com o teto. Caso se modele expansão futura, explicitar capacidade adicional, CAPEX, reposição e capital de giro que sustentem o crescimento antes de recalcular a perpetuidade. Testar 0% e 2%. Com 0%, a receita otimista se mantém em R$ 145,35 milhões. Com 2%, a planilha deve sinalizar que o cenário com capacidade fixa precisa de revisão.
4. **Identificar o período inicial no pro forma.** Alinhar o cabeçalho do Excel e dos slides 18 a 20 ao período registrado após a correção do cronograma. Indicar a data do balanço e o período coberto pela DRE e pela DFC. Conferir se cabeçalhos, notas de fala e valores conciliam nas três demonstrações.
5. **Calcular o retorno nas datas dos fluxos de caixa.** Registrar o CAPEX e os demais desembolsos nos meses previstos de pagamento. Projetar os recebimentos a partir do faturamento e dos prazos comerciais e os pagamentos operacionais a partir dos respectivos vencimentos. Documentar como premissas as datas estimadas. Recalcular VPL, TIR e paybacks simples e descontado a partir dos fluxos mensais. Conferir os totais anuais com a soma dos meses e os valores apresentados com a planilha.

## Tempo de exposição

O roteiro de exposição está estimado em 23 min 20 s, com confirmação pendente no ensaio ao vivo.

## Verificação na v29

1. **TIR.** O recálculo independente confirmou VPL próximo de zero às TIRs conservadoras de **−14,43% em oito anos** e **−47,98% em cinco anos**. Os slides 14 e 22 conciliam com a planilha.
2. **Tesouraria.** O modelo acompanha o último mês do fluxo operacional ou do financiamento. Os saldos mensais com caixa próprio e com dívida conciliam nos cenários base e conservador.
3. **Perpetuidade.** O cenário otimista mantém receita de **R$ 145,35 milhões** e crescimento real de **0%**. A aba Perpetuidade sinaliza quando se informa crescimento incompatível com a capacidade fixa.
4. **Pro forma.** Os slides 18 a 20 identificam a implantação. O balanço mostra a posição no fim do mês 12. A DRE e a DFC cobrem os primeiros 12 meses. Os saldos do balanço e da DFC conciliam.
5. **Fluxos mensais.** O CAPEX e a preparação usam parcelas iguais como premissa provisória, ajustável conforme os marcos cotados. O modelo calcula recebimentos e pagamentos a partir dos prazos comerciais e desconta os fluxos mês a mês. A soma dos meses concilia com os períodos apresentados. O cenário-base tem **R$ 4,05 milhões de VPL em oito anos operacionais** e **R$ 37,83 milhões com perpetuidade**.

Foram conferidos **654 valores** do PowerPoint com a planilha. [PowerPoint v29](Projeto_Aplicado_Ourofino/Ourofino_Projeto_Aplicado_v29.pptx) · [Planilha v8](Projeto_Aplicado_Ourofino/Ourofino_Modelo_Expansao_Argentina_v8.xlsx) · [Conferência v29](Projeto_Aplicado_Ourofino/Conferencia_PPTX_XLSX_v29.csv)
