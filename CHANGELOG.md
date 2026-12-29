# Hitori Laboratório · Histórico de alterações

## 0.16.8 · Windows x64

Estas notas reúnem as alterações desenvolvidas de 0.16.0 a 0.16.8 desde a publicação da 0.15.2. A numeração intermédia identifica etapas de desenvolvimento.

- **Arranque e diagnóstico.** O Início mostra as leituras à medida que chegam. A aplicação adia a preparação das ferramentas, dos relatórios e dos testes até serem utilizados. O processamento de sensores em Rust agrupa amostras e distingue leituras antigas ou incompletas. Se a consulta do BitLocker falhar, a confirmação anterior deixa de aparecer como atual.
- **Temperaturas.** Foram revistas a identificação de várias placas gráficas, a leitura de discos e a interpretação dos identificadores PCI da NVIDIA. A abertura dispensa a instalação de controladores opcionais.
- **GPU e RAM.** Os testes distinguem erro, interrupção e indisponibilidade. O novo Diagnóstico 3D tem três cenas, verificação de capacidade, controlos de imagem e memória gráfica e comparação de sessões Antes e Depois. Permite escolher janela ou ecrã inteiro e resolução de renderização até 8K quando suportada. O teste de stress continua separado.
- **Migração.** A cópia cifrada de favoritos permite escolher os perfis e verificar a importação. O restauro de impressoras revê controladores, preferências e conflitos nas filas e portas de rede. Consulte as [precauções antes de formatar](GUIA.md#antes-de-formatar).
- **Relatórios.** A sincronização opcional mantém uma fila local para PDF e exportações técnicas JSON de GPU e RAM. A aplicação retoma a cópia quando volta a ter acesso ao destino. Continua disponível o envio manual de PDF.
- **Apresentação e distribuição.** O menu identifica o Hitori Laboratório e **Definições → Sobre** reúne a versão e os créditos. As ferramentas opcionais estão disponíveis por ligações oficiais. O ZIP não inclui o instalador do PawnIO.

## [0.15.2](https://github.com/PeteerPT/Hitori-Laboratory-Releases/releases/tag/v0.15.2) · 13 de outubro de 2026

Revisão da identidade, da documentação, dos catálogos de idiomas e da composição dos executáveis. Esta atualização de manutenção não introduziu novas funções.

## Etiquetas anteriores do repositório

O histórico do GitHub conserva as etiquetas [0.15.1](https://github.com/PeteerPT/Hitori-Laboratory-Releases/tree/v0.15.1), [0.15.0](https://github.com/PeteerPT/Hitori-Laboratory-Releases/tree/v0.15.0), [0.14.5](https://github.com/PeteerPT/Hitori-Laboratory-Releases/tree/v0.14.5), [0.14.4](https://github.com/PeteerPT/Hitori-Laboratory-Releases/tree/v0.14.4), [0.14.3](https://github.com/PeteerPT/Hitori-Laboratory-Releases/tree/v0.14.3) e [0.14.2](https://github.com/PeteerPT/Hitori-Laboratory-Releases/tree/v0.14.2). As ligações mostram o estado do repositório em cada etiqueta. A existência de uma etiqueta não garante a disponibilidade de um ZIP.
