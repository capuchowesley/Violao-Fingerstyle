# DigitaHinos FingerStyle

Hinos no violão folk com cutaway (preto, com detalhes bege) com **partitura e tablatura dinâmicas**.

- Tela única: botões **Hinos**, **Instalar** (aplicativo) e **Pix**.
- Menu **Tela**: violão + partitura, só o violão ou só a partitura/tablatura.
- Botão **⬇ PDF**: baixa a partitura/tablatura do hino (segue o formato escolhido no menu Partitura).
- Menu **Partitura**: notação + tablatura, ou só tablatura (com o nome e o diagrama de cada acorde acima da tablatura). A partitura aparece numa moldura 16:9 com 2 a 3 linhas por vez e vira a "página" sozinha.
- Mão esquerda animada (com limite de alcance realista, dedos numerados, que pode ser ocultada em Opções → Mão); sem notinhas subindo.
- Sem tela de edição e sem modo Acompanhamento.
- **Modo Pro** (`pro-config.js` + `apps-script/`): código de uso único por aparelho, validado numa planilha Google. No modo grátis tudo é liberado (todos os hinos, velocidade, PDF, partitura dinâmica); só a **escolha de tom** é Pro. Para voltar a limitar hinos, ajuste `freeHinos`/`previewSec` em `pro-config.js`.

## Publicação
Suba os arquivos no GitHub Pages. A cada versão nova, mude `CACHE_NAME` em `sw.js`.
O workflow `.github/workflows/build-apk.yml` gera o APK (Capacitor).

## Adornos
No soprano o app coloca, em poucos pontos bem escolhidos e fáceis de tocar: ligado (H), puxada (P), slide (sl.) e vibrato (onda). Aparecem na tablatura/PDF e no som (o ligado e a puxada mudam a altura da nota que já soa, o slide desliza entre as casas e o vibrato oscila a altura); podem ser desligados em ⚙ Opções → Adornos.

## Harmonia Cantoral (livro)
O arquivo `hinos/cifras.json` traz as cifras do Hinário 5 (CCB) já alinhadas a compasso e tempo de cada hino; o app transpõe sozinho para o tom escolhido. Hinos que não estão no arquivo usam a harmonia Simples quando se escolhe "Cantoral". Lista dos hinos sem cifra: `hinos/SEM-CIFRA.txt`.

## Desempenho: celulares fracos (modo leve) e sons locais
- **Modo leve (⚡ no topo):** liga sozinho em celulares/tablets e em aparelhos com pouca memória/poucos núcleos. Desliga o reverb, tira os brilhos (`shadowBlur`) do desenho, limita a animação a ~30 quadros/s, reduz a resolução do canvas (máx. 1,5×), usa menos gravações na memória (uma sim, outra não) e solta as notas mais cedo. O botão força ligado/desligado e guarda a escolha. **Segure o ⚡ por ~1 s** para abrir o diagnóstico de áudio (estado, latência, notas atrasadas/puladas, travadas, fps) e testar outra latência (`playback` é o padrão).
- **Som sem picotar:** o contexto de áudio usa a latência `playback` e antecedência maior no agendamento; as notas são entregues ao relógio do áudio em lotes (a cada ~120 ms, 2 s à frente), em vez de um callback por nota na thread principal. Se a tela travar um pouco, as notas já entregues continuam certinhas. A animação lê o mesmo relógio do áudio, então imagem e som não se afastam.
- **Violão desenhado uma vez:** corpo, braço, trastes e números ficam numa camada em cache (só é refeita quando a tela muda de tamanho); a cada quadro desenha apenas as cordas, os dedos e a mão.
- **Sons dentro do app (recomendado):** no GitHub vá em **Actions → "Baixar sons do violão (rodar 1 vez)" → Run workflow**. Ele baixa os sons originais (aço e nylon), converte para mono/MP3 leve e grava as pastas `samples/` e `vendor/` (Tone.js) no repositório. Depois disso, mude o número do `CACHE_NAME` no `sw.js` e gere o app de novo (o APK passa a levar os sons). Também dá para rodar no PC: `node scripts/baixar-samples.js` (precisa de Node, git e ffmpeg). Sem a pasta `samples/`, o app baixa da internet na 1ª vez (a lista de notas fica guardada no aparelho e as gravações no cache).
- `vendor/Tone.js` (versão 14.8.49) já está incluído: o app funciona sem depender do CDN.
- Créditos dos sons: tonejs-instruments, CC-BY 3.0 (https://github.com/nbrosowsky/tonejs-instruments).

## Sons do violão, adornos e letra
- **Três sons:** "Violão de nylon (clássico)" e "Violão de nylon (acústico)" (os dois do tonejs-instruments, ambos de nylon) e **"Violão de aço"**, que vem do SoundFont FluidR3_GM ("Acoustic Guitar (steel)"). Para o de aço ficar dentro do app, rode de novo o workflow **"Baixar sons do violão"** (ele cria `samples/guitar-steel/`); sem isso o app baixa o SoundFont da internet na 1ª vez e guarda no cache.
- **Ligado (H) e puxada (P):** um toque mínimo da nota de origem (corda solta ou casa anterior) cerca de 50 ms antes, e a nota de destino forte. **Slide (sl.):** a nota de destino nasce na altura da casa de origem e desliza até a casa final em ~0,14 s. Os valores estão em `VG_ORN` no `index.html` (`pre`, `ghost`, `boost`, `glide`).
- **Letra:** lida do MusicXML (todos os versos) e escrita abaixo da tablatura, uma linha por verso, alinhada à nota. Vale na tela e no PDF; em **Opções → Letra** dá para ocultar.

