1.1. Descrição da Empresa e Problema
A TransLog Transportes e Logística Ltda. é uma transportadora de médio porte sediada no interior de São Paulo, especializada no transporte rodoviário de cargas fracionadas e fechadas. Atualmente, a empresa gerencia sua frota de veículos, o quadro de motoristas, o histórico de viagens e as manutenções mecânicas por meio de planilhas isoladas e anotações manuais em papel.

Esse modelo descentralizado gera falhas operacionais críticas:

Perda de prazos de vencimento de CNH e manutenções preventivas.

Dificuldade para calcular o custo real de manutenção por veículo e a quilometragem rodada por viagem.

Falta de rastreabilidade sobre quais serviços mecânicos foram executados em cada ordem de serviço.

Duplicidade de cadastros e inconsistência nos contatos de emergência dos motoristas.

O objetivo deste projeto é desenvolver um Sistema de Gestão de Frota e Manutenção Veicular centralizado em banco de dados relacional, garantindo integridade referencial, controle histórico das operações e geração de relatórios gerenciais precisos.

1.2. Entidades, Atributos e Classificação
O sistema é composto por 6 entidades principais:

MOTORISTA: Armazena os dados cadastrais dos condutores ativos da transportadora.

id_motorista — Chave Primária (PK)

cpf — Simples (único)

nome — Simples

data_nascimento — Simples

idade — Derivado (calculado dinamicamente a partir da data_nascimento)

endereco — Composto (subdividido em logradouro, numero, bairro, cidade, uf e cep)

telefone — Multivalorado (um motorista pode cadastrar múltiplos números de contato)

CNH: Registra os dados da Carteira Nacional de Habilitação vinculada a cada motorista.

id_cnh — Chave Primária (PK)

numero_registro — Simples

categoria — Simples (ex: C, D, E)

data_emissao — Simples

data_validade — Simples

VEICULO: Representa os caminhões e utilitários pertencentes à frota da empresa.

id_veiculo — Chave Primária (PK)

placa — Simples (único)

marca — Simples

modelo — Simples

ano_fabricacao — Simples

km_atual — Simples

status — Simples (Disponível, Em Viagem, Em Manutenção)

VIAGEM: Registra os deslocamentos operacionais realizados pelos motoristas com os veículos da frota.

id_viagem — Chave Primária (PK)

origem — Simples

destino — Simples

data_saida — Simples

data_chegada — Simples

km_inicial — Simples

km_final — Simples

distancia_percorrida — Derivado (calculado pela diferença km_final - km_inicial)

ORDEM_SERVICO: Controla as entradas de veículos na oficina para manutenção preventiva ou corretiva.

id_os — Chave Primária (PK)

data_abertura — Simples

data_fechamento — Simples

tipo_manutencao — Simples (Preventiva ou Corretiva)

observacoes — Simples

SERVICO_MANUTENCAO: Catálogo padrão de serviços mecânicos oferecidos/executados pela oficina.

id_servico — Chave Primária (PK)

nome_servico — Simples (ex: Troca de Óleo, Alinhamento, Revisão de Freios)

descricao — Simples

valor_referencia — Simples

1.3. Relacionamentos e Cardinalidades
MOTORISTA — possui — CNH (1:1 — Um para Um): Cada motorista possui exatamente uma CNH ativa cadastrada no sistema, e cada CNH pertence exclusivamente a um único motorista.

MOTORISTA — realiza — VIAGEM (1:N — Um para Muitos): Um motorista pode conduzir várias viagens ao longo do tempo, mas cada viagem é conduzida por um motorista titular.

VEICULO — efetua — VIAGEM (1:N — Um para Muitos): Um veículo pode ser alocado em diversas viagens, mas cada viagem utiliza um único veículo.

VEICULO — passa_por — ORDEM_SERVICO (1:N — Um para Muitos): Um veículo pode gerar várias ordens de serviço ao longo de sua vida útil, enquanto cada ordem de serviço refere-se a um único veículo.

ORDEM_SERVICO — contem — SERVICO_MANUTENCAO (N:N — Muitos para Muitos): Uma ordem de serviço pode contemplar vários tipos de serviços mecânicos simultaneamente, e um mesmo serviço do catálogo pode ser executado em inúmeras ordens de serviço distintas (contendo atributos de relacionamento como quantidade e valor_cobrado).

2. Modelagem Conceitual (DER)
Para a entrega no GitHub, você precisa de uma imagem do DER (.png ou .jpg). Como os professores de Banco de Dados costumam exigir a notação clássica de Peter Chen (retângulos para entidades, losangos para relacionamentos e elipses para atributos — com elipse tracejada para derivado, dupla para multivalorado e ramificada para composto), o melhor caminho é desenhar rapidamente no brModelo ou draw.io (diagrams.net) usando o mapa exato abaixo:

Guia de Montagem Visual no brModelo / draw.io
Entidades (Retângulos): MOTORISTA, CNH, VEICULO, VIAGEM, ORDEM_SERVICO, SERVICO_MANUTENCAO.

Atributos Especiais na Entidade MOTORISTA:

id_motorista: círculo preenchido / sublinhado (PK).

idade: elipse com linha tracejada (Derivado).

telefone: elipse com borda dupla (Multivalorado).

endereco: elipse ligada a 6 elipses menores (logradouro, numero, bairro, cidade, uf, cep) (Composto).

Atributo Especial na Entidade VIAGEM:

distancia_percorrida: elipse com linha tracejada (Derivado).

Losangos de Relacionamento e Cardinalidades:

MOTORISTA (1,1) — <possui> — (1,1) CNH

MOTORISTA (1,1) — <realiza> — (0,N) VIAGEM

VEICULO (1,1) — <efetua> — (0,N) VIAGEM

VEICULO (1,1) — <passa_por> — (0,N) ORDEM_SERVICO

ORDEM_SERVICO (1,N) — <contem> — (0,N) SERVICO_MANUTENCAO (ligue os atributos quantidade e valor_cobrado diretamente no losango <contem>).


erDiagram
    MOTORISTA ||--|| CNH : possui
    MOTORISTA ||--o{ VIAGEM : realiza
    VEICULO ||--o{ VIAGEM : efetua
    VEICULO ||--o{ ORDEM_SERVICO : passa_por
    ORDEM_SERVICO }o--o{ SERVICO_MANUTENCAO : contem

    MOTORISTA {
        int id_motorista PK
        string cpf
        string nome
        date data_nascimento
        int idade "Derivado"
        string endereco "Composto"
        string telefone "Multivalorado"
    }

    CNH {
        int id_cnh PK
        string numero_registro
        string categoria
        date data_emissao
        date data_validade
    }

    VEICULO {
        int id_veiculo PK
        string placa
        string marca
        string modelo
        int ano_fabricacao
        int km_atual
        string status
    }

    VIAGEM {
        int id_viagem PK
        string origem
        string destino
        timestamp data_saida
        timestamp data_chegada
        int km_inicial
        int km_final
        int distancia_percorrida "Derivado"
    }

    ORDEM_SERVICO {
        int id_os PK
        date data_abertura
        date data_fechamento
        string tipo_manutencao
        string observacoes
    }

    SERVICO_MANUTENCAO {
        int id_servico PK
        string nome_servico
        string descricao
        decimal valor_referencia
    }
