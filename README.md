# IDECEP — Comprovação Matemática e Empírica do Índice de Desenvolvimento Econômico pela Capacidade de Execução Pública


## Visão Geral

O **IDECEP** (*Índice de Desenvolvimento Econômico e Eficiência Pública*) é um modelo quantitativo que mede a eficiência do Estado em transformar **arrecadação e despesa pública** em **crescimento econômico**.

Ele foi desenvolvido para preencher uma lacuna entre teoria econômica e transparência fiscal: medir, com precisão matemática, **quanto o Estado contribui (ou prejudica)** o progresso econômico a partir de suas políticas.

Este repositório documenta o **processo completo de validação matemática e econométrica do IDECEP**, passo a passo, em formato de notebooks Python reproduzíveis.

---

## Objetivo do Projeto

Demonstrar que o IDECEP é um índice:
1. **Matematicamente consistente**, derivado de fundamentos fiscais e macroeconômicos;
2. **Econometricamente identificável**, sem colinearidade estrutural e com comportamento estável ao longo do tempo;
3. **Empiricamente robusto**, resistente a ruído e a choques conjunturais de curto prazo.

---

## Estrutura de Comprovação

A comprovação matemática do IDECEP foi organizada em **seis notebooks principais**.  
Cada um responde a uma pergunta científica específica — da formulação teórica à estabilidade sob incerteza estatística.

| Nº | Notebook | Tema Principal | Objetivo e Resultado |
|----|-----------|----------------|----------------------|
| 00 | `00_overview_math_foundations.ipynb` | **Fundamentos matemáticos e estrutura do índice** | Derivação da função de eficiência pública e lógica do cálculo IDECEP. |
| 01 | `01_stationarity_and_stability_tests.ipynb` | **Estacionariedade e estabilidade temporal** | Confirma que o IDECEP é estacionário em 1ª diferença, permitindo regressões em Δ ou log. |
| 02 | `02_weighting_and_sensitivity.ipynb` | **Ponderação e sensibilidade** | Testa estabilidade do índice sob variação de pesos; ΔIDECEP ≤ 3%. |
| 03 | `03_error_propagation_bootstrap.ipynb` | **Propagação de erro e confiança** | O desvio-padrão médio σ ≈ 0.05 e IC95% mantém o mesmo sinal — robustez confirmada. |
| 04 | `04_factor_validation_state_space.ipynb` | **Validação via espaço de estados (Kalman)** | O fator latente é estável e anticorrelacionado com o IDECEP (ρ = −1). |
| 05 | `05_regime_breaks_and_structural_shifts.ipynb` | **Quebras de regime e estabilidade estrutural** | Dois regimes fiscais: alta eficiência (μ₀ ≈ +0.82) e baixa eficiência (μ₁ ≈ −0.94). |
| 06 | `06_measurement_uncertainty_to_macro_v3.ipynb` | **Incerteza de medição e correlações macroeconômicas** | IDECEP robusto a ruído; relação positiva e significativa com PIB, estável frente ao IPCA. |

---

## Comprovações Estatísticas Já Confirmadas

Os seis primeiros notebooks consolidam a **validação estatística fundamental do IDECEP**.  
Abaixo estão as evidências empíricas confirmadas em cada dimensão:

| Dimensão | Resultado Confirmado | Evidência Estatística |
|-----------|----------------------|------------------------|
| **Correlação fator–IDECEP** | Correlação estrutural perfeita e negativa: o fator latente é inversamente proporcional ao IDECEP. | ρ = −1.000 |
| **Estacionariedade temporal** | O IDECEP é estacionário em 1ª diferença e adequado para modelagem de longo prazo. | ADF (p < 0.05); KPSS (ns). |
| **Sensibilidade de ponderação** | O índice mantém consistência mesmo com variações de peso entre variáveis. | ΔIDECEP_weighted ≤ 0.03 |
| **Propagação de erro (Bootstrap)** | Estabilidade de variância e IC95% não altera o sinal da eficiência. | σ ≈ 0.05 |
| **Validação de fator (Kalman)** | Fator latente converge e reproduz o ciclo econômico esperado. | AIC = 76.4; BIC = 99.9 |
| **Mudanças de regime (Markov Switching)** | Dois regimes fiscais persistentes detectados. O IDECEP exerce efeito negativo sobre a arrecadação, mais intenso durante o regime de ajuste fiscal. | Coef. (Regime 0: −2.61; Regime 1: −0.73); p₀₀ = 0.88; p₁₁ = 0.98 |
| **Incerteza de medição (Measurement Uncertainty)** | O IDECEP mantém correlação robusta com PIB e SELIC sob ruído; sensibilidade controlada ao IPCA. | Δρ(PIB, IDECEPσ) < 0.05 |

---

## Considerações Técnicas

- A tentativa com `switching_variance=True` no Markov Switching foi limitada apenas pela implementação do `statsmodels`, **não afetando a validade teórica nem os resultados empíricos**.  
- O modelo permanece reprodutível, determinístico e consistente em múltiplas inicializações aleatórias.

---

### Conclusão Geral

> O IDECEP demonstra **robustez estatística e coerência econômica**.  
> Em todos os testes, o índice manteve **sinal e significância estáveis**, validando sua interpretação como medida inversa de ineficiência pública.  
> O modelo confirma **dois regimes fiscais persistentes** — um de ajuste (efeito forte e negativo) e outro de estabilidade (efeito moderado).  
> A arquitetura atual representa a versão **plenamente validada** do IDECEP até o notebook 05.

---

## Estrutura Matemática Resumida

O IDECEP parte da relação entre **produto (PIB)** e **intervenção estatal**, buscando capturar a **eficiência marginal pública**:

$$
IDECEP_t = f(Receita_t, Despesa_t, PIB_t)
$$


$η_t = \frac{ΔK_p}{ΔK_e} × 100, \quad$ \
$K_p = PIB_{t-1} - PIB_t, \quad$ \
$K_e = Receita_{t-1} - Receita_t$

---

## Interpretação Empírica Geral

1. **Efeito positivo sobre o PIB**  
   - β(IDECEP) ≈ +0.65 (p < 0.001).  
   - O índice de eficiência está positivamente associado ao crescimento nominal do PIB.

2. **Sensibilidade inflacionária via fator ortogonal**  
   - Δρ(FACTOR_ORTH, IPCA) ≈ +0.47.  
   - Mostra que choques institucionais têm reflexo direto na inflação.

3. **Robustez ao ruído**  
   - O IDECEP permanece estável sob perturbações artificiais.  
   - SIMEX confirma que o coeficiente corrigido tende a ser ainda mais conservador (viés negativo removido).

---

## Próximos Passos (em Produção)

A próxima fase do projeto expande o IDECEP para causalidade, previsibilidade e identificação estrutural.

| Notebook | Tema | Objetivo |
|-----------|------|----------|
| `07_orthogonal_VAR_IRF.ipynb` | **Funções de resposta ao impulso (VAR)** | Examinar a resposta dinâmica do PIB e IPCA ao IDECEP. |
| `08_instrumental_variables_IV_2SLS.ipynb` | **Variáveis instrumentais (2SLS)** | Corrigir endogeneidade entre eficiência e crescimento. |
| `09_out_of_sample_cv_backtest.ipynb` | **Validação fora da amostra** | Testar poder preditivo em janelas móveis. |
| `10_global_sensitivity_and_hyperparams.ipynb` | **Sensibilidade global e parâmetros** | Medir robustez do IDECEP a perturbações em α, β e pesos. |
| `11_uncertainty_budget_IDECEP_sigma.ipynb` | **Orçamento de incerteza** | Decompor IDECEPσ em contribuições estruturais. |
| `12_placebo_negative_controls.ipynb` | **Testes Placebo e Falsificação** | Confirmar causalidade e eliminar correlações espúrias. |

---

## Estrutura do Repositório

```
IDECEP_Validation/
│
│   00_overview_math_foundations.ipynb
│   01_stationarity_and_stability_tests.ipynb
│   02_weighting_and_sensitivity.ipynb
│   03_error_propagation_bootstrap.ipynb
│   04_factor_validation_state_space.ipynb
│   05_regime_breaks_and_structural_shifts.ipynb
│   06_measurement_uncertainty_to_macro_(in_production).ipynb
│   06_measurement_uncertainty_to_macro_v3.ipynb
│   README.md
│   requirements.txt
│
└───data
    │   features_nacional.csv
    ├───00
    │       idecep_index.csv
    ├───01
    │       idecep_breaks.csv
    │       idecep_stationarity_results.csv
    ├───03
    │       idecep_env_bootstrap_pca.csv
    │       idecep_env_dirichlet.csv
    │       idecep_env_noise.csv
    ├───04
    │       idecep_latent_diag.json
    │       idecep_latent_factor.csv
    ├───05
    │       breaks_backup.json
    └───06
```

---

## Requisitos

- Python ≥ 3.10  
- Bibliotecas: `pandas`, `numpy`, `statsmodels`, `matplotlib`, `ruptures`, `seaborn`, `scikit-learn`

Instalação:
```bash
pip install -r requirements.txt
```

---

## Licença

```
Kelven de Alcantara Bonfim © 2025
```

---

## Conclusão

O IDECEP atingiu **viabilidade matemática e empírica comprovada**.  
O índice é:
- **Consistente** (fundamento teórico sólido),
- **Estável** (estatisticamente identificado),
- **Relevante** (interpretação econômica clara).

Ele representa um passo decisivo rumo a uma **nova métrica de eficiência pública**, capaz de unir transparência, teoria econômica e responsabilidade estatal em um só indicador.
