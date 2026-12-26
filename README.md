# Modelo de cardápio

Página de demonstração para restaurante, marmitaria ou confeitaria. O restaurante, os pratos e os preços são fictícios.

Ver a página: https://kellyr5.github.io/modelo-cardapio/

O cliente escolhe os itens, vê o total e monta a mensagem de WhatsApp com o pedido pronto. Encomendas de bolos e salgados pedem uma data com pelo menos 2 dias.

## Para adaptar

Tudo fica em `index.html`, sem bibliotecas:

- `WHATSAPP`: número com 55 e DDD, só números. Vazio, a página só mostra a mensagem.
- `MENU`: itens e preços. Use `encomenda: true` no que precisa de data.
- `SEMANA`: prato de cada dia.
- Troque nome, endereço, horário, imagem de prévia e retire os avisos de demonstração.
