
-- Tabela escola
CREATE TABLE escola (
    id INTEGER PRIMARY KEY,
    nome TEXT,
    endereco TEXT,
    cidade TEXT,
    telefone TEXT
);

-- Tabela Professores (ligada à escola)
CREATE TABLE Professores (
    id INTEGER PRIMARY KEY,
    nome TEXT,
    disciplina TEXT,
    salario REAL, 
    escola_id INTEGER,
    FOREIGN KEY (escola_id) REFERENCES escola(id)
    
    
);

-- Tabela alunos (ligada à escola)
CREATE TABLE alunos (
    id INTEGER PRIMARY KEY,
    nome TEXT,
    idade INTEGER,
    turma TEXT,
    escola_id INTEGER,
    FOREIGN KEY (escola_id) REFERENCES escola(id)
);


INSERT INTO escola VALUES
(1, 'Escola Horizonte Azul', 'Rua A, 101', 'São Paulo', '111111111'),
(2, 'Colégio Sol Nascente', 'Rua B, 202', 'São Paulo', '222222222'),
(3, 'Instituto Nova Geração', 'Rua C, 303', 'São Paulo', '333333333'),
(4, 'Escola Caminho do Saber', 'Rua D, 404', 'São Paulo', '444444444'),
(5, 'Colégio Ponto do Saber', 'Rua E, 505', 'São Paulo', '555555555');


INSERT INTO Professores VALUES
(1,'Carlos','Matemática',3000,1),
(2,'Mariana','Português',3000,2),
(3,'João','História',3000,3),
(4,'Fernanda','Geografia',3000,4),
(5,'Ricardo','Física',3000,5);


INSERT INTO alunos VALUES
(1,'Ana',16,'3A',1),
(2,'Lucas',15,'2B',2),
(3,'Beatriz',17,'3C',3),
(4,'Pedro',14,'1A',4),
(5,'Juliana',16,'2C',5);

SELECT
    Professores.id,
    Professores.nome,
    Professores.disciplina,
    Professores.salario,
    escola.nome AS escola
FROM Professores
INNER JOIN escola
ON Professores.escola_id = escola.id;

SELECT
    alunos.id,
    alunos.nome,
    alunos.idade,
    alunos.turma,
    escola.nome AS escola
FROM alunos
INNER JOIN escola
ON alunos.escola_id = escola.id;
