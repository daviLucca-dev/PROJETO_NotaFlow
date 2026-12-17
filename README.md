# NotaFlow

Aplicação web local para controle de notas fiscais.

## Como abrir
1. Extraia o ZIP.
2. Abra `index.html` em um navegador atualizado (Chrome, Edge ou Firefox).
3. Cadastre notas manualmente ou importe arquivos XML de NF-e.

## Recursos
- Cadastro manual de número, data, cliente e valor total.
- Importação em lote de XML de NF-e e PDF/DANFE. XML lê os campos estruturados; PDF usa extração de texto e tenta OCR em documentos digitalizados.
- Indicadores de faturamento, quantidade e média.
- Gráfico anual e resumo mensal.
- Busca, filtro por mês e exclusão.
- Exportação de lançamentos para CSV.
- Persistência local via localStorage.

## Observações
- Os dados ficam no armazenamento local do navegador e neste dispositivo/perfil.
- Não há servidor, login ou sincronização entre dispositivos.
- XML é o formato recomendado para importação confiável. PDFs são interpretados por extração de texto e OCR no navegador; layouts variados e digitalizações podem exigir conferência manual. A leitura de PDF depende de conexão com a internet para carregar as bibliotecas de leitura.
- O sistema soma o campo `vNF` da NF-e. Confirme se esse é o critério contábil desejado para sua operação.
