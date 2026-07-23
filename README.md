# resumo-lab2
Durante este laboratório, aprofundei meus conhecimentos sobre os Acordos de Nível de Serviço, conhecidos pela sigla SLA — *Service Level Agreement*. Esses acordos estabelecem os compromissos de disponibilidade e conectividade assumidos pela Microsoft para cada serviço do Azure. Os percentuais podem variar de acordo com o serviço, sua categoria, o plano contratado e a arquitetura utilizada.

A disponibilidade costuma ser medida ao longo de um período de cobrança. Dessa forma, um SLA de 99,9%, por exemplo, admite um tempo de indisponibilidade maior do que um SLA de 99,99%. Quanto maior o percentual, menor é o período máximo de inatividade previsto. Também compreendi que o SLA não deve ser interpretado apenas como uma garantia simples de funcionamento, pois o contrato apresenta condições específicas, formas de medição, responsabilidades e possíveis exceções.

Caso a disponibilidade mensal fique abaixo do percentual estabelecido, o cliente pode ter direito a créditos de serviço, desde que o problema e a solicitação atendam aos critérios definidos no contrato daquele serviço. Portanto, não se trata necessariamente de um ressarcimento integral ou automático, mas de uma compensação calculada de acordo com os termos do SLA.

Também fomos apresentados à documentação oficial do Azure, disponível no Microsoft Learn. Por meio dela, é possível consultar explicações sobre os serviços da plataforma, tutoriais, exemplos de código, referências técnicas, boas práticas de arquitetura e orientações para configuração e gerenciamento de recursos. Essa documentação é uma ferramenta essencial para esclarecer dúvidas e apoiar o desenvolvimento de soluções na nuvem.

Outro assunto estudado foi a redundância de dados no Azure Storage. A redundância consiste na criação de múltiplas cópias dos dados, reduzindo o risco de perda causado por falhas de hardware, indisponibilidade de datacenters, falhas em zonas de disponibilidade ou problemas em uma região inteira.

Entre as principais opções de redundância apresentadas estão:

* **LRS — Locally Redundant Storage:** mantém várias cópias dos dados dentro de um único datacenter da região principal. É a alternativa de menor custo, mas oferece proteção limitada contra falhas que afetem todo o datacenter.
* **ZRS — Zone-Redundant Storage:** replica os dados de forma síncrona entre três ou mais zonas de disponibilidade dentro da mesma região, oferecendo maior proteção contra falhas em uma zona específica.
* **GRS — Geo-Redundant Storage:** mantém cópias dos dados na região principal e também realiza a replicação assíncrona para uma região secundária geograficamente distante.
* **GZRS — Geo-Zone-Redundant Storage:** combina a redundância entre zonas na região principal com a replicação geográfica para uma região secundária, proporcionando um nível mais elevado de proteção e resiliência.

Com este laboratório, compreendi que a escolha de um SLA ou de um modelo de redundância não deve considerar apenas o maior percentual de disponibilidade. Também é necessário avaliar o custo, a importância dos dados, os riscos aceitáveis, a região utilizada e os requisitos de continuidade da aplicação. Uma solução bem planejada deve equilibrar disponibilidade, segurança, resiliência e investimento.
