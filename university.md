
## db-university

## Dipartimento:
- id BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
- nome VARCHAR(100) NOT NULL

## Corso_Laurea:
- id BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
- nome VARCHAR(150) NOT NULL,
- tipo VARCHAR(100),
- dipartimento_id BIGINT NOT NULL,
- FOREIGN KEY (dipartimento_id) REFERENCES dipartimenti(id)

## Corsi:
- id BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
- nome VARCHAR(150) NOT NULL,
- descrizione TEXT,
- corso_laurea_id BIGINT NOT NULL,
- FOREIGN KEY (corso_laurea_id) REFERENCES corsi_laurea(id)
  
## Insegnanti:
- id BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
- nome VARCHAR(100)NOT NULL,
- cognome VARCHAR(100)NOT NULL,
- email VARCHAR(150) UNIQUE,

## corso_insegnante:
- id BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
- corso_id BIGINT NOT NULL,
- insegnante_id BIGINT NOT NULL,
- FOREIGN KEY (corso_id) REFERENCES corsi(id),
- FOREIGN KEY (insegnante_id) REFERENCES insegnanti(id)

## studenti:
- id BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
- nome VARCHAR(100),
- cognome VARCHAR(100),
- matricola VARCHAR(20) UNIQUE,
- corso_laurea_id BIGINT NOT NULL,
- FOREIGN KEY (corso_laurea_id) REFERENCES corsi_laurea(id)
  
## appelli:
- id BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
- data_appello DATE NOT NULL,
- aula VARCHAR(50),
- corso_id BIGINT NOT NULL,
- FOREIGN KEY (corso_id) REFERENCES corsi(id)
  
## appelli_studenti:
- id BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
- appello_id BIGINT NOT NULL,
- studente_id BIGINT NOT NULL,
- voto TINYINT, 
- FOREIGN KEY (appello_id) REFERENCES appelli(id),
- FOREIGN KEY (studente_id) REFERENCES studenti(id)
