# Desafio 02 — Análise Exploratória com Python: Falta de Água na Vila Palmeira (São Luís - MA)

**Trilha:** Ciência de Dados  
**Integrante:** Antônio José Lobato Nogueira  

---

## Estrutura do Repositório

```text
Desafio02/
├── dados/
│   └── base_falta_agua_vila_palmeira.csv   # Base original intacta (366 registros)
├── analise_falta_agua_vila_palmeira.ipynb  # Notebook executado e comentado
├── requirements.txt                        # Dependências do projeto
└── README.md                               # Documentação completa da entrega
```

---

## 1. A Base Escolhida
* **Arquivo:** [`dados/base_falta_agua_vila_palmeira.csv`](dados/base_falta_agua_vila_palmeira.csv)
* **Descrição:** Base simulada para fins educacionais contendo **366 linhas** e **11 colunas**, representando registros de interrupções no abastecimento de água em **10 logradouros reais** do bairro Vila Palmeira, em São Luís (MA), entre **01/04/2026 e 30/09/2026**.
* **Por quê:** Dá continuidade direta ao tema do Desafio 01, permitindo comparar na prática a evolução de uma planilha estática (40 linhas) para uma análise reproduzível em Python com volume maior de dados (> 300 linhas).

---

## 2. As Perguntas Investigadas
1. **Quais ruas da Vila Palmeira concentram o maior número de interrupções e o maior tempo médio e acumulado sem água?**  
   *Relevância:* Permite à equipe de manutenção e saneamento priorizar investimentos, vistorias de rede e envio de caminhões-pipa para os pontos mais críticos.
2. **Como as interrupções se distribuem ao longo dos dias da semana e turnos do dia?**  
   *Relevância:* Ajuda a identificar horários de pico de reclamações e planejar escalas operacionais preventivas.
3. **As interrupções nos finais de semana duram mais do que nos dias úteis?**  
   *Relevância:* Avalia se há necessidade de reforço no plantão de fim de semana para reduzir o tempo de resposta à população.

---

## 3. Preparação dos Dados
A base original foi mantida sem alterações em `dados/`. No notebook, foi criada uma cópia em memória para tratamento:
* **Remoção de duplicatas:** 6 linhas duplicadas foram identificadas e removidas (`drop_duplicates()`), restando **360 registros únicos**.
* **Padronização de texto:** Remoção de espaços extras nas extremidades dos nomes das ruas (`str.strip()`).
* **Conversão de tipos:** Conversão de `data_ocorrencia`, `dt_inicio` e `dt_retorno` para `datetime`.
* **Tratamento de valores ausentes:**
  * 5 valores nulos em `duracao_horas` foram recalculados exatamente a partir da diferença entre `dt_retorno` e `dt_inicio`.
  * 6 valores nulos em `categoria_problema` foram preenchidos com `"Não informada"` para não perder registros válidos nas demais colunas.
* **Engenharia de atributos:** Criação das colunas `dia_semana`, `grupo_dia` (`Dia Útil` vs. `Fim de Semana`), `hora_inicio` e `turno`.

---

## 4. Análise e 5. Estatística e Visualizações
* Foram calculadas medidas de tendência central (média, mediana), dispersão (desvio padrão, variância, IQR, mínimo e máximo) e tabelas de frequência por impacto, categoria, rua, dia da semana e turno.
* Os gráficos (barras horizontais, mapa de calor `Dia × Turno`, boxplot e histograma com KDE) mostram que:
  * A **Rua Santa Júlia** lidera em quantidade de ocorrências, duração média e tempo total acumulado sem água.
  * Os turnos da **Manhã (06h–11h)** e da **Noite (18h–23h)** concentram o maior volume de registros.

---

## 6. Teste de Hipótese
* **Hipótese Nula ($H_0$):** A duração média das interrupções é igual em dias úteis e finais de semana ($\mu_{\text{Fim de Semana}} = \mu_{\text{Dia Útil}}$).
* **Hipótese Alternativa ($H_1$):** A duração média das interrupções é diferente entre os dois grupos ($\mu_{\text{Fim de Semana}} \neq \mu_{\text{Dia Útil}}$).
* **Testes aplicados:** Teste t de Welch (`equal_var=False`) e teste não paramétrico de Mann-Whitney U, com nível de significância $\alpha = 0{,}05$.
* **Resultado:** O `valor-p` obtido foi muito inferior a `0,05` (detalhado na saída executada do notebook), levando à **rejeição de $H_0$**. A diferença observada é estatisticamente significativa e não decorre apenas do acaso.

---

## 7. Conclusões
* Os dados evidenciam desigualdade territorial entre as ruas do bairro, concentração de ocorrências nos horários de maior consumo (manhã e noite) e maior tempo de interrupção nos finais de semana.
* **Limitação:** Por se tratar de uma base simulada para fins educacionais, os resultados não representam medições reais da rede de abastecimento da Vila Palmeira.

---

## 8. Reflexão
* **O que ficou mais fácil em Python do que em planilha:** Limpeza automatizada de duplicatas e espaços extras, recálculo de valores ausentes via timestamps, geração de múltiplos gráficos padronizados em poucas linhas e execução de testes estatísticos formais (Shapiro-Wilk, Welch e Mann-Whitney) com reprodutibilidade garantida.
* **Organização do trabalho:** Trabalho realizado individualmente, estruturado nas 5 etapas da análise exploratória (carregar/limpar, explorar, descrever, testar e comunicar).

---

## Como Executar na IDE (VS Code / Jupyter)
1. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
2. Abra `analise_falta_agua_vila_palmeira.ipynb` e clique em **Reiniciar e Executar Tudo** (*Restart & Run All*).
3. ## EXECUTE UM CÓDIGO DE CADA VEZ COMEÇANDO PELO 1 QUE CARREGA OS DADOS, AS PERGUNTAS SÓ FUNCIONAM SE CARREGAR OS DADOS

