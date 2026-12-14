# Auditoría cuantitativa 2026

[English](#quantitative-audit-2026)

Dos artículos de **[Zahra Moradi (@Zahraaa88)](https://github.com/Zahraaa88)** sobre la evaluación fuera de muestra de modelos para oro y el efecto de los costos de financiación en estrategias de seguimiento de tendencia. Investigación con fines educativos. Las comprobaciones de ejecución se hicieron en demo, sin arriesgar capital real.

## Artículos y resultados

| Artículo | Diseño | Resultado |
| --- | --- | --- |
| [Oro y aprendizaje profundo](article1_gold_deep_learning_audit_v3.md) · [Leer en Gueta Quant](https://guetaquant.com/blog/oro-aprendizaje-profundo-auditoria/) | Oro horario, validación walk-forward de 2022 a 2026, con 2022–2024 reservados para evaluación fuera de muestra | AUC direccional inferior a 0,50 en los tres años reservados. El indicador ATR obtuvo un AUC medio de 0,637 frente a 0,621 del ensamble para rupturas de volatilidad. |
| [Donchian 55/20 y costos de CFD](article2_trend_following_broker_economics_v3.md) · [Leer en Gueta Quant](https://guetaquant.com/blog/donchian-55-20-costos-cfd/) | Simulación de cinco ETF, escenario con costos de CFD observados en demo y extensión a 11 criptoactivos | Los ETF superaron por poco el umbral inicial (Sharpe 0,302 frente a 0,300). Con los swaps de demo, el Sharpe cayó a −0,286. En cripto, la caída máxima fue de −46,32 % y llegó a −42,63 % con swaps en cero. |

## Cómo interpretar los resultados

- **Oro.** El resultado inicial de 64 operaciones fue exploratorio. Quedaron documentadas 13 configuraciones previas al walk-forward y se desconoce el total de ensayos. El análisis de noticias y FinBERT usó un calendario parcial de 6.679 eventos tras fallas de descarga. Los modelos basados en datos de mercado y la referencia ATR prescindieron de ese calendario.
- **ETF y CFD.** Los USD 88.022,35 de financiación corresponden a una simulación con capital compartido. Los USD 94.497,38 corresponden a la suma de cinco simulaciones independientes. Se usaron precios ajustados de ETF como aproximación. Las tasas de demo corresponden a una observación puntual.
- **Cripto.** Incluso con swaps en cero, la caída superó el límite de −15 %. Las cinco operaciones con mayor ganancia en dólares generaron el 97,9 % de la ganancia neta. El universo excluye activos retirados de la oferta del bróker. Su efecto no se estimó.

## Datos y reproducibilidad

Este repositorio contiene los artículos y sus resultados resumidos. El archivo de ejecución, los registros por operación y las series originales de proveedores permanecen privados. Los artículos describen los protocolos y señalan las limitaciones de los datos. Para reproducir las cifras se necesitan el código, las configuraciones y las versiones de los datos que se usaron en cada ejecución.

## Cómo citar

Moradi, Zahra (2026). Cita el título del artículo correspondiente y enlaza su archivo desde la tabla. Los estudios [Gueta Research #001 y #002](https://github.com/guetaquant-byte/guetaquant-research) son investigaciones separadas.

---

# Quantitative Audit 2026

[Español](#auditoría-cuantitativa-2026)

Two articles by **[Zahra Moradi (@Zahraaa88)](https://github.com/Zahraaa88)** examine out-of-sample model performance on gold and the effect of financing costs on trend following. Educational research. Execution checks used a demo account with no real capital at risk.

## Articles and results

| Article | Design | Result |
| --- | --- | --- |
| [Gold and deep learning](article1_gold_deep_learning_audit_v3.md) · [Read on Gueta Quant](https://guetaquant.com/blog/oro-aprendizaje-profundo-auditoria/) | Hourly gold, 2022–2026 walk-forward evaluation, with 2022–2024 held out during development | Directional AUC stayed below 0.50 in all three held-out years. The ATR feature averaged 0.637 AUC versus 0.621 for the ensemble on volatility breakouts. |
| [Donchian 55/20 and CFD costs](article2_trend_following_broker_economics_v3.md) · [Read on Gueta Quant](https://guetaquant.com/blog/donchian-55-20-costos-cfd/) | Five-ETF simulation, demo CFD financing scenario, and an 11-asset crypto extension | The ETF basket narrowly cleared its initial gate (Sharpe 0.302 versus 0.300). Under the demo swap schedule, Sharpe fell to −0.286. Crypto maximum drawdown was −46.32%, and reached −42.63% with swaps set to zero. |

## How to interpret the results

- **Gold.** The initial 64-trade result was exploratory. Thirteen pre-walk-forward configurations were recorded, and the total number of trials is unknown. The news and FinBERT variants used a partial calendar of 6,679 events after download failures. The market-only models and ATR baseline excluded that calendar.
- **ETFs and CFDs.** The $88,022.35 financing total comes from the shared-equity portfolio simulation. The $94,497.38 total is the sum of five standalone simulations. Adjusted ETF prices served as proxies. The demo rates were collected at a single point in time.
- **Crypto.** Drawdown exceeded the −15% limit even with swaps set to zero. The five highest-profit trades in dollar terms produced 97.9% of net profit. The universe excludes assets delisted by the broker. The effect of that selection was not estimated.

## Data and reproducibility

This repository publishes the articles and their summary results. The run archive, trade-level logs, and original vendor series remain private. The articles describe the protocols and data limitations. Reproducing the reported figures requires the code, configurations, and data snapshots used in the original runs.

## How to cite

Moradi, Zahra (2026). Cite the relevant article title and link to its file in the table. [Gueta Research #001 and #002](https://github.com/guetaquant-byte/guetaquant-research) are separate studies.
