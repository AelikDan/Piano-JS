# Projeto Piano (HTML, CSS e JavaScript)

## Visão Geral
Este projeto cria um **piano virtual no navegador** usando:

- **HTML** – estrutura da página  
- **CSS** – aparência e layout  
- **JavaScript** – funcionamento e geração de som  

O usuário pode tocar notas **clicando nas teclas** ou **usando o teclado do computador**.

### Desenvolvimento

- Desenvolvemos nossas habilidades em JavaScript e CSS e já aplicamos o nosso conhecimento em HTML para fazer o projeto visual do piano simples. Tendo tido pequenas melhorias ao longo do tempo, como ajustes no CSS e ajustes do som que era produzido


## HTML

Define os elementos da página.

O piano fica dentro de:

`<div class="caixa">`

As **teclas brancas** representam notas naturais (DO, RE, MI, FA, SOL, LA, SI).

As **teclas pretas** representam sustenidos (#) e são posicionadas sobre as teclas brancas.

---

## CSS

Define o visual do piano:

- fundo da página
- tamanho das teclas
- posicionamento
- efeitos de tecla pressionada

A caixa do piano usa **flexbox** para organizar as teclas.

---

## JavaScript

Controla o funcionamento do piano.

Utiliza a **Web Audio API** para gerar som.

A função `tocarNota(freq)` cria:

- **Oscillator** → gera a frequência da nota  
- **Gain** → controla o volume  

As frequências das notas são armazenadas em um objeto `notas`.

O JavaScript também detecta:

- **cliques nas teclas**
- **teclas pressionadas no teclado**

---

## Conclusão

O projeto demonstra como **HTML, CSS e JavaScript** podem ser usados juntos para criar uma **aplicação interativa no navegador**, resultando em um piano virtual funcional.

