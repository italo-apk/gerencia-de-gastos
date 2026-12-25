# Documentação Inicial e Conceituação — Gerência de Gastos

## 1. Problema Social Identificado
No Brasil, altos índices de endividamento e inadimplência atingem grande parte da população. Um dos principais fatores comportamentais por trás desse cenário é a cultura do "comprar agora e pagar depois", baseada na percepção de que, se a parcela mensal "cabe no orçamento", a compra é segura. Sem visualizar a soma acumulada dessas pequenas parcelas ao longo dos meses, o consumidor compromete sua renda futura e entra em ciclos de superendividamento.

## 2. Conceito da Solução
O **Gerência de Gastos** é uma aplicação web gratuita, rápida e acessível (estilo guia de bolso financeiro) que permite ao usuário controlar entradas, gastos à vista e compras parceladas em um só lugar — sem precisar criar conta, pagar assinatura ou conectar dados bancários.

## 3. Objetivos do Projeto
- **Visibilidade imediata:** mostrar claramente quanto entrou, quanto saiu à vista, quanto está preso em parcelas e qual é a previsão real de economia do mês.
- **Prevenção de dívidas antes da compra:** oferecer um simulador instantâneo e um "Semáforo da Compra" para avaliar o impacto de um novo parcelamento antes de passar o cartão.
- **Educação financeira prática:** integrar orientações diretas (limite de 30% de parcelas, Método 50-30-20 e estratégia Bola de Neve) dentro da própria rotina de controle.

## 4. Público-Alvo Beneficiado
- Estudantes universitários e jovens em início de carreira;
- Trabalhadores assalariados e autônomos que utilizam cartão de crédito no dia a dia;
- Famílias brasileiras que buscam uma alternativa simples e gratuita a planilhas complexas ou aplicativos pagos.

## 5. Arquitetura e Tecnologias Utilizadas
- **HTML5 Semântico:** estrutura acessível e organizada em seções modulares.
- **CSS3 Moderno:** layout responsivo (*mobile-first* com barra de navegação inferior no celular e barra lateral no desktop), variáveis CSS e suporte a Tema Claro/Escuro.
- **JavaScript (ES6+):** cálculos em tempo real, geração dinâmica de gráficos em **SVG puro** (sem dependência de bibliotecas pesadas), exportação de extrato em **CSV** e persistência de dados no navegador via **`LocalStorage`**.
- **GitHub & GitHub Pages:** versionamento de código e hospedagem pública gratuita.

## 6. Roadmap (Próximas Evoluções)
- [ ] Transformar a aplicação em PWA (instalável no celular com uso offline);
- [ ] Adicionar filtro e histórico comparativo entre meses diferentes;
- [ ] Criar alertas configuráveis para datas de vencimento de faturas.
