# RAM e sombras distantes no Edge 60

Esta rodada usa três mudanças independentes no APK experimental para o driver ARM Mali.

| Caminho | Mudança | Limite |
| --- | --- | --- |
| RAM transitória | Reutiliza o menor buffer livre que cabe no pedido. Nas submissões, confere até uma vez por segundo se há buffers extras ociosos há pelo menos 10 s. Preserva até dois buffers do tamanho regular. Buffers grandes de um pico podem ser retirados mesmo quando o conjunto restante é pequeno. | Usa a sequência de conclusão da fila e finaliza as cópias de volta para a CPU antes de liberar um buffer. A quantidade devolvida é a das alocações do app. O RSS pode variar conforme o alocador e o driver. |
| RAM de texturas | Com escala interna fixa de 25% ou 50%, aloca texturas 2D BC1/2/3/7 elegíveis a partir do segundo mip. A tradução reutiliza o remapeamento de uploads e views do modo de pouca RAM. | O segundo mip tem metade da largura e da altura. Materiais vistos de perto e elementos que usam essas texturas podem perder detalhe. Mapas de dados BC4/5, HDR BC6H, alvos de renderização, texturas pequenas e texturas de um único mip ficam fora do experimento. |
| GPU | No jogo 1.8.2, pula os draws da terceira cascata do sol somente quando o pass usa a última camada de um alvo de profundidade D16 de 896×896 e três camadas. Os clears e as duas cascatas próximas seguem o fluxo normal. | Objetos distantes podem perder parte da sombra. A medida cobre esse pass, e o shader de iluminação continua amostrando a camada. O ganho total depende da cena e do driver. |

O limite anterior de 300 quadros só conferia a ociosidade quando a alocação entrava no caminho lento. A 10 FPS, 300 quadros levam 30 s. O caminho novo usa o relógio do host e faz a conferência durante submissões regulares.

O corte de mip vale para novas alocações. Ajuste a escala e reabra o processo antes de medir. A textura volta a ter o mip completo quando usada em cópias ou como destino de renderização. Uma escolha explícita em `LARECOMP_HALF_TEXTURES` prevalece e o modo geral de pouca RAM mantém sua política existente. Os bytes originais do jogo continuam disponíveis para os caminhos que precisam da textura completa.

Após a revisão de qualidade visual, o corte de mip e o corte da terceira cascata exigem ativação explícita, inclusive no APK experimental. A política de liberação de buffers continua independente.

A otimização da terceira cascata parte de uma [identificação já documentada no projeto](../OTIMIZACOES-ADRENO750-2026-11.md). Ela preserva as dimensões físicas e a quantidade de camadas do alvo, de modo que as coordenadas e os descritores usados pelo shader continuam válidos. As outras versões do jogo mantêm as três cascatas.

## APK experimental

O GitHub Actions compilou e verificou a assinatura e os componentes ARM64 do APK `0.5.3-beta-mali-memory-shadow-mips`, no commit `d6ea69905f39d1fe7733369501025500b1473b89`. O ZIP contém o APK, `SHA256SUMS` e `COMMIT`. [Artefato do Actions](https://github.com/VictorGNW/BOTWRecompAndroid/actions/runs/46236248743/artifacts/15299597810).

## Comparação no aparelho

Mantenha o mesmo save, câmera e configurações com **Sombras ligadas**. Use o mesmo APK em todos os testes. Altere um controle por rodada, iniciando o processo novamente para aplicar:

| Controle | Ligado | Desligado | Procure no log |
| --- | --- | --- | --- |
| `LARECOMP_MALI_TRANSIENT_TRIM` | `1`, padrão no experimental para Mali | `0`, política anterior | `[mali-ring] retired … MiB` e tamanho do `ring` |
| `LARECOMP_MALI_LOW_SCALE_MIPS` | `1`, para Mali em 25% e 50% | `0`, padrão nas builds revisadas | `[mali-mips]` e bytes das texturas nas linhas de memória |
| `LARECOMP_MALI_SKIP_FAR_SHADOW` | `1`, para Mali com jogo 1.8.2 | `0`, cascata distante ativa por padrão nas builds revisadas | `[mali-shadow] far_cascade_draws_skipped` |

O APK usa o pacote `com.botwrecomp.android.mali`. Para repetir os 720p e 50% relatados, mantenha saída em 720p e escala interna fixa de 50% nas duas execuções. Meça PSS e tempo de GPU antes do teleporte e após 30–60 s no mesmo ponto. Para medir o efeito das sombras, compare um trecho com cache quente e visibilidade de objetos distantes. Guarde a memória das texturas, a do anel e o PSS em colunas separadas.

```sh
pkg=com.botwrecomp.android.mali
activity="$pkg/com.botwrecompandroid.BOTWRecompAndroidActivity"
adb shell am force-stop "$pkg"
adb shell am start -n "$activity" --es env LARECOMP_MALI_LOW_SCALE_MIPS=0
adb shell dumpsys meminfo "$pkg"
```

Troque a variável no comando pelo experimento a medir. Para cada comparação, use `0` na primeira execução e `1` na segunda. Faça a leitura de memória com o save já carregado.

Os testes automatizados verificaram a reutilização por tamanho, a preservação de buffers em voo, a ordem da cópia de volta para CPU, o envelhecimento dos buffers, a seleção de escala e formato para os mips e os critérios de identificação da cascata. Também passaram as regressões de timing dos passes, conversão BCn, escala e upload de render targets com Vulkan simulado. O tempo de GPU, o RSS e a qualidade no Edge 60 ficam para a medição em hardware.

## Reenvio por linhas de texturas lineares

`LARECOMP_MALI_PARTIAL_TEXTURE_UPLOAD=1` ativa o experimento no driver proprietário ARM Mali. A detecção por páginas e hash ainda decide quando reavaliar a imagem. Nas texturas de cor 2D lineares, nativas e controladas pela CPU, o uploader compara os texels de cada linha com os bytes enviados anteriormente e agrupa da primeira à última linha alterada em uma única cópia. Alterações só no padding da linha não geram cópia. O primeiro envio, a perda do snapshot e a recriação da imagem usam a extensão completa.

O cache reaproveita até oito snapshots de até 1 MiB. Texturas comprimidas, escaladas, com múltiplos mips ou camadas, e recursos já controlados pela GPU seguem os caminhos existentes. A cópia mantém a fila gráfica existente, que suporta granularidade de um texel, e ordena escritas repetidas na mesma imagem. [Granularidade da fila no Vulkan](https://docs.vulkan.org/refpages/latest/refpages/source/VkQueueFamilyProperties.html)

No Vulkan simulado, duas linhas alteradas em uma imagem de 60 × 32 texels de 8 bytes produziram uma região contígua de três linhas. São 1.440 bytes de staging nessa primeira cópia, frente a 15.360 bytes no caminho integral. O teste também verifica preservação da imagem inteira, outra atualização na mesma submissão e o fallback. O volume de cópia observado no teste não mede RAM de processo nem frame time no aparelho. Para A/B, alterne `0` e `1` e compare os bytes de staging em `LARECOMP_TEXTURE_TRACE=1`, o tempo de CPU e os hitches.
