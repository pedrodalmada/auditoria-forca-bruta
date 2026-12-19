# Auditoria de Segurança: Ataques de Força Bruta

Projeto educacional desenvolvido como desafio prático da DIO, com o objetivo de compreender ataques de força bruta, identificar riscos em serviços vulneráveis e documentar medidas de proteção.

## Objetivos
- Preparar um laboratório isolado de segurança.
- Identificar serviços vulneráveis.
- Realizar testes controlados com Medusa.
- Analisar os riscos de credenciais fracas ou padrão.
- Documentar resultados e medidas de mitigação.

## Ambiente utilizado
- VirtualBox
- Kali Linux
- Metasploitable 2
- Nmap
- Medusa 2.3

## Topologia do laboratório
| Máquina | Endereço IP |
|---|---|
| Kali Linux | 192.168.56.101 |
| Metasploitable 2 | 192.168.56.102 |

As máquinas foram configuradas em uma rede Host-only, isolada da rede externa.

## Testes realizados

### 1. Auditoria do serviço FTP
- Porta analisada: 21/TCP
- Serviço identificado: vsftpd 2.3.4
- Ferramenta de teste: Medusa
- Resultado: credencial padrão identificada com sucesso.
- Usuário: msfadmin
- Senha: msfadmin

Relatório detalhado: [docs/ftp.md](docs/ftp.md)

Evidência: [evidencias/medusa-ftp.txt](evidencias/medusa-ftp.txt)

### Próximas etapas
- [ ] Teste de autenticação em formulário web com DVWA.
- [ ] Teste controlado de autenticação SMB.
- [ ] Documentação dos resultados adicionais.

## Medidas de prevenção
- Remover ou alterar credenciais padrão.
- Utilizar senhas fortes e exclusivas.
- Implementar limitação de tentativas de autenticação.
- Monitorar logs de acesso.
- Restringir serviços por firewall.
- Desativar serviços desnecessários.
- Preferir protocolos seguros, como SFTP, em vez de FTP.

## Considerações finais
O teste FTP demonstrou que credenciais padrão representam um risco real de acesso não autorizado. A atividade reforça a importância de configurações seguras, políticas de senhas e monitoramento de autenticação.

## Aviso
Todos os testes foram realizados em ambiente virtual próprio e isolado, exclusivamente para fins educacionais. Não foram realizados testes contra sistemas de terceiros.
