# Componentes e ferramentas

## Sensores opcionais

A aplicação abre sem instalar um controlador. As fontes disponíveis no Windows e nos controladores gráficos continuam a depender do equipamento. Algumas medições de CPU, placa gráfica e placa principal podem ficar indisponíveis. O diagnóstico com carga exige proteção térmica confirmada.

Para ativar o módulo adicional nesta versão, faça o seguinte numa cópia gravável do Hitori Laboratório.

1. Feche a aplicação. Consulte a [página oficial de LibreHardwareMonitorLib 0.9.6 no NuGet](https://www.nuget.org/packages/LibreHardwareMonitorLib/0.9.6) e os termos do projeto.
2. Selecione **Download package**. Crie a pasta `Ferramentas\Sensores` junto de `HitoriLab.exe` e guarde o ficheiro **sem extrair** como `LibreHardwareMonitorLib.0.9.6.nupkg`. Confirme que não tem a extensão adicional `.zip`.
3. Confirme o SHA-256 do pacote. A aplicação valida o pacote e a biblioteca x64 antes de a carregar em memória.
4. Abra novamente a aplicação e consulte **Temperaturas → Configurar sensores**. Se o equipamento exigir acesso adicional, consulte o [projeto PawnIO](https://pawnio.eu/) e a política do responsável pelo equipamento. A abertura da aplicação não instala controladores.

```powershell
Get-FileHash -Algorithm SHA256 .\Ferramentas\Sensores\LibreHardwareMonitorLib.0.9.6.nupkg
```

SHA-256 do pacote opcional 0.9.6  
`60DB5E0D9135F4658B385CAE139D3B9EAEAC0A8E867D322D20B5DBE4C4039197`

Se o valor diferir, não utilize o ficheiro. Não coloque DLL avulsas na raiz da aplicação. Para deixar de utilizar o módulo, feche a aplicação e retire o ficheiro `.nupkg` da pasta. Esta operação não altera os controladores instalados no Windows.

## Ferramentas externas

O ZIP inclui ligações para os sites oficiais. Cada ferramenta tem condições de utilização próprias, que podem depender do uso profissional. Confirme a origem, os direitos de utilização e a assinatura antes de executar qualquer utilitário.

| Finalidade | Fornecedor |
| --- | --- |
| Assistência remota com autorização | [AnyDesk](https://anydesk.com/en/downloads/windows) |
| Avaliação de desempenho | [PerformanceTest](https://www.passmark.com/products/performancetest/download.php) |
| Consulta de controladores | [Driver Booster](https://www.iobit.com/en/driver-booster.php) |
| Desempenho de discos | [CrystalDiskMark](https://crystalmark.info/en/software/crystaldiskmark/) |
| Estado dos discos | [CrystalDiskInfo](https://crystalmark.info/en/software/crystaldiskinfo/) |
| Informação gráfica | [GPU-Z](https://www.techpowerup.com/gpuz/) |
| Carga gráfica | [FurMark](https://geeks3d.com/furmark/downloads/) |

## Avisos da distribuição

O ficheiro `TERCEIROS.txt` identifica as bibliotecas, as respetivas versões e as fontes disponibilizadas pelos autores. A pasta `Licenses` inclui licenças e avisos para os componentes de execução .NET e Rust, bibliotecas de hardware e áudio, PDF e tipos de letra. Conserve estes ficheiros junto da aplicação.
