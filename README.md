1. Cenário
1.1 Descrição da empresa

A Biblioteca Comunitária Saber em Rede é uma biblioteca fictícia mantida pela prefeitura de uma cidade de médio porte do interior de São Paulo. Fundada em 2005, ela atende estudantes, professores, aposentados e moradores em geral. Possui cerca de 500 títulos distintos e mais de 500 exemplares físicos, e cadastra novos leitores todos os meses.

1.2 Problema
Hoje todo o controle é feito em fichas de papel e planilhas soltas, o que causa:
Perda de controle dos empréstimos: ninguém sabe ao certo quais exemplares estão emprestados e com quem.
Atrasos sem cobrança: não há cálculo automático de dias de atraso nem de multa.
Cadastro duplicado de leitores: o mesmo leitor aparece em várias fichas, com telefones e endereços diferentes.
Dificuldade de consulta: é difícil saber quais livros de um autor ou de uma editora existem no acervo, ou quais são os mais emprestados.
Carteirinhas sem controle: não se sabe quais estão vencidas ou bloqueadas.

1.3 Necessidade
A biblioteca precisa de um banco de dados relacional que centralize leitores, carteirinhas, acervo (livros, autores, editoras e exemplares) e empréstimos. Com ele, a equipe poderá registrar empréstimos e devoluções, calcular multas, consultar o acervo e gerar relatórios gerenciais.

1.4 Entidades e atributos
Entidade	Atributos	Tipo de atributo
LEITOR	id_leitor	Chave primária
	nome, cpf, data_nascimento, email	Simples
	endereço (rua, número, bairro, cidade, uf)	Composto
	telefone	Multivalorado
	idade	Derivado (de data_nascimento)
CARTEIRINHA	id_carteirinha	Chave primária
	numero, data_emissao, data_validade, status	Simples
EDITORA	id_editora	Chave primária
	nome, cnpj, cidade	Simples
LIVRO	id_livro	Chave primária
	titulo, isbn, ano_publicacao, num_paginas	Simples
AUTOR	id_autor	Chave primária
	nome, nacionalidade	Simples
EXEMPLAR	id_exemplar	Chave primária
	codigo_tombo, estado_conservacao, status	Simples
EMPRESTIMO	id_emprestimo	Chave primária
	data_emprestimo, data_prevista, data_devolucao, valor_multa	Simples
	dias_atraso	Derivado (data_devolucao − data_prevista)
    
1.5 Relacionamentos
Relacionamento	Cardinalidade	Regra de negócio
LEITOR — CARTEIRINHA	1:1	Cada leitor possui uma única carteirinha, e cada carteirinha pertence a um único leitor.
EDITORA — LIVRO	1:N	Uma editora publica vários livros, mas cada livro pertence a uma única editora.
LIVRO — EXEMPLAR	1:N	Um livro pode ter várias cópias físicas, e cada exemplar é de um único livro.
LEITOR — EMPRESTIMO	1:N	Um leitor faz vários empréstimos, e cada empréstimo é de um único leitor.
EXEMPLAR — EMPRESTIMO	1:N	Um exemplar pode ser emprestado várias vezes ao longo do tempo, mas cada empréstimo é de um único exemplar.
LIVRO — AUTOR	N:N	Um livro pode ter vários autores, e um autor pode escrever vários livros.
1.6 Regras de negócio
O leitor só pode pegar livros se a carteirinha estiver ativa e dentro da validade.
O prazo padrão de empréstimo é de 14 dias.
A multa é de R$ 0,50 por dia de atraso.
Um exemplar só pode estar em um empréstimo em aberto por vez.
O CPF do leitor e o ISBN do livro são únicos.
