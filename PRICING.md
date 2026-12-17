# Preços automáticos

Em `products.js`, altere `card` para definir o preço atual no cartão.
O site calcula automaticamente, pelas regras de `pricing.js`:

- Pix: 5% de desconto, com o resultado arredondado para o real inteiro mais próximo. Valores terminados em 50 centavos arredondam para cima.
- Parcelamento: preço no cartão dividido por 3, exibido com duas casas decimais.
- Promoção: diferença entre `previousCard` e `card`, em porcentagem inteira. Mantenha `previousCard` como o preço anterior verdadeiro.

Use `pixPrice` apenas quando houver um preço específico no Pix. A regata canelada usa R$ 60 no cartão e R$ 55 no Pix. Nos demais produtos, o Pix é calculado a partir de `card`.

Exemplos: R$ 99 no cartão → R$ 94 no Pix e 3x de R$ 33. R$ 159 → R$ 151 no Pix e 3x de R$ 53.

A sacola soma o Pix arredondado de cada unidade, preservando os preços apresentados nos produtos. Não aplica novamente o desconto sobre o total. Catálogo, produto, ordenação, sacola e mensagem do WhatsApp usam os mesmos preços calculados.
