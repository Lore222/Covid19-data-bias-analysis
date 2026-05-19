


# 🦠 Covid-19 Data Bias Analysis

Questo progetto analizza l'andamento epidemiologico del COVID-19 evidenziando come la struttura di un dataset possa indurre a gravi errori di interpretazione statistica se i dati non vengono aggregati correttamente (Data Literacy).

### 🚀 Cosa dimostra questa analisi?
1. **Qualità dei Dati:** L'analisi descrittiva iniziale mostra la presenza di anomalie (es. record con contagi giornalieri negativi in Colombia), indice di ricalcoli retroattivi da parte delle autorità sanitarie.
2. **Il "Caso Iran" (Paradosso dell'Aggregazione):** Se si analizza il dataset calcolando una media semplice per riga, l'Iran appare erroneamente come il paese con la media di contagi più alta (superiore a USA e Cina). 
3. **La Spiegazione del Bias:** Questa distorsione è puramente geografica. Nel dataset, USA e Cina frammentano i dati in decine di righe (suddivise per stati/province), abbassando la media per riga. L'Iran inserisce un unico grande totale nazionale per riga. 
4. **La Correzione:** Aggregando i dati sull'ultima data disponibile a livello nazionale, viene calcolato il reale *Case Fatality Rate (CFR)*: l'Iran si attesta al ~2.76%, dimostrando come l'anomalia iniziale fosse solo un miraggio statistico dovuto alla granularità del file.
