# Base técnica Mali

Referências oficiais e notas próprias para BOTWRecompAndroid — Mali Edition. Fonte de verdade normativa: especificação Vulkan; recomendações de fornecedor não substituem requisitos de correção. Consultado em 2026-11-28.

- [Arquitetura](architecture.md)
- [Vulkan e renderização](vulkan.md)
- [Shaders e texturas](shaders-textures.md)
- [Android e drivers](android.md)
- [Profiling e testes](profiling.md)

Dispositivo-alvo: Motorola Edge 60, Dimensity 7300, Mali-G615 MC2. Registrar versão real do driver e capacidades em cada teste. Não presumir suporte a extensões pela versão do Android. Nenhuma otimização descrita aqui foi validada no fork.

- [Rodada experimental 1 no Edge 60](round-01.md)

- [BCn para ASTC com shader v3](bcn-astc-v3.md)

- [RAM de texturas, buffers transitórios e sombras distantes](memory-shadow.md)

- [Assinatura dos APKs e atualização da edição Mali](apk-signing.md)

## Rodada de correção e estabilidade

O fork incorporou três mudanças do original nesta rodada. O caminho proprietário Mali exige o vendor ARM, para distinguir o Huawei Maleoon, que também informa o identificador de driver ARM. O Android espaça novas tentativas de criar uma sessão ADPF e para após três falhas. A tradução de listas de comandos reutiliza buffers de cópia e as chamadas nativas ao runtime reduzem acessos a TLS. [Identificação do driver](https://github.com/mamcjr/BOTWRecompAndroid/commit/2621e48) · [ADPF](https://github.com/mamcjr/BOTWRecompAndroid/commit/de432ff) · [CPU](https://github.com/mamcjr/BOTWRecompAndroid/commit/aac533d)

As verificações usaram compilação de objetos Android ARM64 nos modos regular e experimental, testes de lógica no host e Vulkan simulado. A correção do clear implícito passou em regressões distintas para cópia de feedback e leitura in-place. Não há nesta rodada medições de FPS, RAM ou estabilidade em aparelho. O caminho do original que transcodifica BC3 e BC5_UNORM pela CPU fica para integração separada: ele altera a escolha de formato, as cópias e as views também tocadas pelo ASTC v3 do fork.
