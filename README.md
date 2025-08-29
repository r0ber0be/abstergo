# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 28/08/25
Empresa: Abstergo Industries  
Responsável: Robson Lopes 

## Introdução  
Este relatório apresenta o processo de implementação de ferramentas em cloud computing na empresa Abstergo Industries. Foram **elencados 3 serviços AWS** tendo como principal objetivo **reduzir custos**, que por sua vez também melhora a comunicação entre parceiros comerciais.  

## Descrição do Projeto  
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

### Etapa 1  
- **Nome da ferramenta:** Amazon S3 (Simple Storage Service)  
- **Foco da ferramenta:** Armazenamento de dados e documentos de forma segura e escalável.  
- **Descrição de caso de uso:** Atualmente, os documentos da Abstergo tais como notas fiscais e relatórios são armazenados localmente, gerando altos custos de servidores físicos e manutenção. Todos os arquivos podem ser migrados para a nuvem ao substituir o servidor local pelo Amazon S3, resultando em um pagamento conforme o espaço utilizado.  
  - **Redução de custos:** Eliminação de servidores locais, manutenção e backups manuais.  
  - **Principal ganho:** Escalabilidade automática e alta disponibilidade de dados para compartilhamento rápido com parceiros e farmácias.  

### Etapa 2  
- **Nome da ferramenta:** Amazon RDS (Relational Database Service)  
- **Foco da ferramenta:** Banco de dados gerenciado para centralizar pedidos, clientes e controlar estoques.  
- **Descrição de caso de uso:** Para consolidar pedidos vindos de diversas farmácias e empresas, a Abstergo faz com que cada filial armazene seus dados individualmente, o que aumenta o retrabalho e gera inconsistências. Com o Amazon RDS, o banco de dados será unificado, com backups automáticos e escalabilidade sob demanda.  
  - **Redução de custos:** Menor necessidade de equipe para manutenção de banco, eliminação de servidores físicos e menos falhas de integração.  
  - **Principal ganho:** Centralização e confiabilidade das informações, o que permite a geração de relatórios em tempo real.  

### Etapa 3  
- **Nome da ferramenta:** Amazon EC2 + Auto Scaling  
- **Foco da ferramenta:** Hospedagem de aplicações corporativas (Sistema de vendas e controle de distribuição).  
- **Descrição de caso de uso:** Atualmente, os sistemas internos da Abstergo são executados em máquinas locais que exigem alto investimento em hardware e são pouco flexíveis em horários de pico (como grandes pedidos mensais de redes de farmácias). Com o EC2 e Auto Scaling, é possível pagar apenas pela capacidade de processamento utilizada, aumentando ou diminuindo automaticamente os servidores conforme a demanda.  
  - **Redução de custos:** Evita ociosidade de servidores em períodos de baixa demanda e elimina custos de atualização de hardware.  
  - **Principal ganho:** Flexibilidade e escalabilidade com boa performance mesmo em momentos de pico de pedidos.  

---

**Resultado:** Espera-se uma redução significativa dos custos relacionados a infraestrutura (como servidores, armazenamento e banco de dados), maior escalabilidade e uma comunicação mais rápida e confiável entre a Abstergo e seus parceiros.  
