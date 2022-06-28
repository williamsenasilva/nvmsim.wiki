# NVMSim - Wiki

## Simuladores

#### Sniper
>>>
Sniper é um simulador multi-core de arquiteturas de hardware. Ele é utilizado para simulação de processadores multi-core x86, em alto nível de abstração. Nele o tempo de execução obtido por simulação não corresponde ao tempo existente no mundo real, nem o processador simulado corresponde ao processador da máquina onde está sendo realizada a simulação.
>>>
* [Como começar](http://snipersim.org/w/Getting_Started)
* [Forum](http://groups.google.com/group/snipersim)
* [Manual](http://snipersim.org/documents/sniper-manual.pdf)
* [Dúvidas frequentes](http://snipersim.org/w/Frequently_Asked_Questions)
* [Principais comandos](principais-comandos)

#### NVMain
>>>
NVMain é um simulador de memória que suporta tecnologias DRAM e NVM. Para DRAM segue a mesma abordagem de outros simuladores específicos de DRAM. Para NVM, além da modelagem de parâmetros de temporização e potência, modela características específicas como resistência e alta energia de gravação.
>>>
* [Instalação](instalacao-do-nvmain)
* [Documentação oficial](https://bitbucket.org/mrp5060/nvmain/src/default/README)

## Tecnologias auxiliares

#### Git 
>>>
Git é um sistema de controle de versões distribuído, usado principalmente no desenvolvimento de software, mas pode ser usado para registrar o histórico de edições de qualquer tipo de arquivo.
>>>
* [Instalação](instalacao-do-git)
* [Principais comandos](principais-comandos-do-git)

#### Docker
>>>
Docker é uma tecnologia de software que fornece contêineres, promovido pela empresa Docker, Inc. O Docker fornece uma camada adicional de abstração e automação de virtualização de nível de sistema operacional no Windows e no Linux.
>>>
* [Instalação](docker-instalation)
* [Instalação do Docker Compose](docker-compose-instalation)
* [Principais comandos](docker-main-commands)
* [Publicar imagem no Docker Hub](docker-hub-push-image)

#### PinPlay
A Binary Instrumentation Tool
* [Downloads](https://software.intel.com/en-us/protected-download/366522/366520/)
* [Guia do usuário](https://software.intel.com/sites/landingpage/pintool/docs/97619/Pin/html/)

#### SPEC CPU 2006
The SPEC CPU® 2006 benchmark is SPEC's industry-standardized, CPU-intensive benchmark suite, stressing a system's processor, memory subsystem and compiler.
* [Instalação](instalacao-do-nvmain)
* [Documentação oficial](https://bitbucket.org/mrp5060/nvmain/src/default/)

## Logs

#### Simulações
Logs das simulações realizadas
* [Logs da geração dos gráficos de tempo e latência](logs-generate-graphs)

#### Testes com memória persistente
* [Dados da máquina host](logs-nvmtests-host-info)
* [Logs dos testes em memória](logs-nvmtests-tests-in-memory)
* [Logs dos testes no disco](logs-nvmtests-tests-in-disk)
* [Logs dos testes na memória persistente](logs-nvmtests-tests-in-nvm)

## Testes
Documentação dos testes realizados
* [Testes de instalação do Sniper](tests-build-sniper)
* [Testes de execução de binários no Sniper](tests-run-sniper)
* [Testes de instalação do SPEC CPU2006](tests-spec-cpu2006-installation)
* [Testes de instalação, execução e verificação do SPEC CPU2006](tests-spec-cpu2006-installation-running-and-checking)
* [Testes de execução de binários do SPEC CPU2006 no Sniper](tests-run-spec-cpu2006-on-sniper)
* [Testes de execução do NVMain](tests-run-nvmain)
* [Testes de execução do NVMain no Sniper](tests-run-nvmain-on-sniper)
* [Teste de benchmark no Sniper](tests-run-benchmarks-on-sniper)
* [Teste de mapeamento com memória DRAM e NVM](tests-mapping-with-dram-and-nvm)

## Útil
Ferramentas úteis 

#### Screen
Gerenciador de sessões de terminal
* [Configuração](config-screen)

## Alterações
Partes do código alteradas
* [Alterações no código fonte do Sniper](sniper-changelog)
* [Alterações no código fonte do NVMain](nvmain-changelog)

## Links úteis
* [Markdown](https://docs.gitlab.com/ee/user/markdown.html)