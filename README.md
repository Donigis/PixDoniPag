# PagaFácil & PIX Balcão PRO (APK Android)

Aplicativo offline para geração de QR Code PIX de balcão, leitura de boletos/contas de consumo e controle financeiro local.

## O que ele faz

- **Colar código do banco**: cola o PIX Copia e Cola (mesmo quebrado em várias linhas ou no meio de uma mensagem do WhatsApp) e gera o QR Code. Também aceita a linha digitável de boletos.
- **Raio-X do código**: mostra banco, chave e recebedor, e avisa sobre código alterado, incompleto, já pago ou com chave diferente da usual.
- **Dividir conta**: um QR Code para cada pessoa, com 10% de serviço opcional.
- **Carnê PIX**: parcelas com vencimento e QR Code, prontas para imprimir (4 por folha A4) e acompanhar.
- **Código de barras em tela cheia**: para pagar o boleto direto no leitor.
- **Controle do caixa**: gráfico dos últimos 7 dias, fechamento pelo WhatsApp e planilha para o Excel.

Os dados ficam só no aparelho. Use **Histórico > Backup** para guardar uma cópia.

## Como gerar o APK pelo GitHub Actions

1. Suba todos os arquivos deste projeto para o seu repositório no GitHub (mantenha a pasta `.github/workflows/build-apk.yml`).
2. Acesse a aba **Actions** do repositório.
3. Aguarde a execução do workflow **Build APK PagaFácil PIX** concluir.
4. Baixe o arquivo **PagaFacil-PIX-Balcao-APK** na seção **Artifacts**, extraia o `.zip` e instale o `app-debug.apk` no seu celular Android.
