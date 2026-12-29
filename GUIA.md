# Hitori Laboratório · Guia de utilização

## Abrir a aplicação

1. Confirme a origem do ZIP para Windows x64 e compare o SHA-256 com o valor publicado. Se forem diferentes, interrompa a operação.
2. Extraia o ZIP completo para uma pasta nova e gravável. Conserve a versão anterior e os respetivos dados. Mantenha as subpastas junto de `HitoriLab.exe`.
3. Abra `HitoriLab.exe`. Confirme o pedido de administrador do Windows apenas num computador autorizado. Mantenha as proteções do sistema ativas.

As ferramentas opcionais têm ligações para as páginas oficiais. Confirme as condições de utilização de cada ferramenta. A aplicação pode abrir sem o controlador opcional de temperatura. Algumas leituras poderão ficar indisponíveis.

## Guardar e enviar relatórios

A pen conserva os originais. Proteja-a e escolha uma pasta de destino com acesso restrito. Confirme que tem autorização para copiar os relatórios, incluindo os que já estão na pen.

**Envio manual.** Em **Relatórios → Diretório PDF**, escolha uma pasta dedicada. Com o envio automático desligado, use **Enviar PDFs** para copiar os PDF visíveis da árvore de relatórios, mantendo as subpastas. Escolher a pasta, por si só, mantém o envio manual.

**Sincronização automática.**

1. Com o destino disponível, escolha uma pasta local, uma partilha de rede ou uma pasta sincronizada pelo cliente oficial de nuvem. Em vários computadores, prefira um caminho estável como `\\servidor\partilha\LAB`. A sessão do Windows precisa de acesso à pasta.
2. Selecione **Relatórios PDF**, **Exportações técnicas JSON de GPU e RAM** ou ambos. Reveja o destino antes de escolher **Autorizar e ativar**. A autorização abrange ficheiros elegíveis atuais e futuros em qualquer computador onde abrir esta cópia da aplicação.
3. Pode trabalhar sem rede e fechar a aplicação. Ao reabrir a mesma cópia com acesso ao destino, a fila retoma em segundo plano. Use **Sincronizar agora** para uma verificação completa ou **Pausar** para suspender o envio na sessão atual.
4. Para mudar o destino ou os tipos, escolha **Desativar e revogar**. As cópias anteriores e os originais permanecem onde estão.

**Enviados** conta ficheiros confirmados na pasta, incluindo os que já tinham conteúdo idêntico. Confirme a entrega remota no cliente de nuvem. **Pendentes** inclui falhas e conflitos. Se só o original local mudou, a nova cópia recebe um sufixo. Se outra pessoa alterou o destino, compare as versões e guarde-as com nomes distintos.

Ambos os modos excluem as cópias de navegadores e impressoras e os registos locais de diagnóstico 3D guardados na pasta de dados.

## Antes de formatar

- **Navegadores.** Crie uma cópia cifrada dos favoritos de cada perfil e valide a importação no navegador de destino. Guarde os grupos como pastas de favoritos ou use a sincronização suportada pelo navegador. O titular trata das palavras-passe diretamente no navegador. O novo formato não abre cópias integrais antigas. Prepare e verifique uma nova cópia na origem antes de formatar.
- **Impressoras.** Guarde a cópia e o ficheiro de integridade juntos em suporte protegido. Antes de restaurar, reveja as filas, portas, controladores, preferências e permissões de partilha. A aplicação preserva uma fila existente com o mesmo nome. Confirme a impressão no equipamento autorizado.

## Diagnóstico 3D

Em **Centro de testes → Diagnóstico 3D**, selecione a placa e escolha **Verificar capacidade** para consultar as fontes disponíveis sem iniciar as cenas. Se faltar proteção térmica, consulte o motivo e use **Guardar TXT** para o conservar. Não force o ensaio.

Para comparar **Antes** e **Depois**, mantenha a mesma máquina, placa, resolução de renderização, intensidade, duração e condições de ensaio. Interrompa o teste se observar anomalias. Reveja o relatório antes de o entregar. Um teste sem erros observados não certifica o equipamento.
