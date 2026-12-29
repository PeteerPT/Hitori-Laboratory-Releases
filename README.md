# Hitori Laboratório

Aplicação portátil de diagnóstico e assistência técnica para Windows 10 e 11 x64. Reúne inventário, temperaturas, testes de memória e gráficos, migração e relatórios PDF. Este repositório distribui a aplicação e a documentação.

**[Descarregar Hitori Laboratório 0.16.8 para Windows x64](https://github.com/PeteerPT/Hitori-Laboratory-Releases/releases/download/v0.16.8/Hitori-Laboratorio-0.16.8-win-x64.zip)** · [SHA-256](https://github.com/PeteerPT/Hitori-Laboratory-Releases/releases/download/v0.16.8/SHA256SUMS.txt) · [Última versão](https://github.com/PeteerPT/Hitori-Laboratory-Releases/releases/latest)

[Guia de utilização](GUIA.md) · [Histórico de alterações](CHANGELOG.md) · [Sensores, ferramentas e licenças](COMPONENTES.md)

## Primeira utilização

1. Descarregue o ZIP acima. Os arquivos *Source code* que o GitHub gera contêm apenas o conteúdo deste repositório.
2. Na pasta onde o guardou, abra o PowerShell e execute o comando abaixo. Compare o resultado com o valor publicado. Se diferir, descarte a cópia.
3. Extraia a pasta completa para uma localização nova e gravável. Mantenha o conteúdo de `Runtime`, `Licenses` e as restantes subpastas junto do executável.
4. Abra `HitoriLab.exe`. Confirme o pedido de administrador apenas num computador autorizado. Mantenha o antivírus e o SmartScreen ativos.

```powershell
Get-FileHash -Algorithm SHA256 .\Hitori-Laboratorio-0.16.8-win-x64.zip
```

SHA-256 do ZIP 0.16.8  
`2FEAAEA152B79A5D8929E258B82F34984C98D12BA0F8CC556C22E5EAF7F81A7C`

## Atualizar da 0.15.2

**A passagem para a 0.16.8 é manual.** Guarde a pasta anterior e faça uma cópia de segurança dos relatórios e dos dados. Extraia a nova versão numa pasta separada, sem misturar executáveis. A instalação limpa não importa automaticamente os dados da pasta antiga. Se precisar de regressar, feche a aplicação e abra a cópia anterior.

O canal de atualização automática continua na **0.15.2**. A indicação de que essa versão está atualizada refere-se ao canal assinado. Os dois ficheiros `hito-update.json` e `hito-update.json.sig` mantêm o manifesto original da 0.15.2 para os clientes existentes. A aplicação verifica a assinatura, a versão, a arquitetura, o tamanho e o SHA-256. Não há pacote de atualização automática da 0.16.8.

## O que muda

- O **Diagnóstico 3D** permite selecionar a GPU, a resolução e a duração, consultar a capacidade e comparar duas sessões. O teste de stress continua separado.
- Em **Relatórios**, escolha o destino dos PDF. O envio manual continua disponível. A sincronização automática exige autorização e conserva os originais.
- Em **Migração**, prepare favoritos cifrados por perfil e reveja as filas e portas de impressoras. As palavras-passe e sessões ficam fora da cópia.
- A distribuição pública tem **sete ligações oficiais** para utilitários externos. As ferramentas, o módulo avançado de sensores e o instalador do controlador são opcionais e obtidos em separado. [Como ativar as leituras adicionais](COMPONENTES.md#sensores-opcionais).

## Limites e privacidade

Os ensaios automatizados usam dados sintéticos. Faltam a confirmação em equipamentos físicos, o restauro entre computadores, a impressão e a sincronização em redes reais. A disponibilidade dos sensores depende do equipamento e dos controladores. Uma leitura em falta ou um teste sem erros observados não certifica o estado do computador.

Proteja a pen e as pastas de destino. Antes de partilhar um relatório, reveja os identificadores e dados pessoais. Não publique aqui cópias de perfis, registos privados, credenciais ou dados de clientes.

Desenvolvido por Hitori, com assistência do Codex na implementação, nos testes e na documentação.
