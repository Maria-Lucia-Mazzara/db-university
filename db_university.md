USE db_university;
SELECT `date_of_birth`
FROM `students`
WHERE YEAR(date_of_birth) = 1990
ORDER BY `date_of_birth` ASC;

# conta quanti ragazzi ci sono del 1990
SELECT COUNT(id)
FROM `students`
WHERE YEAR(date_of_birth) = 1990;

# seleziono tutte le materie che hanno più di 10 crediti
SELECT `name`, `cfu`
FROM `courses`
WHERE `cfu` > 10
ORDER BY `cfu` ASC;

#tot materie
SELECT COUNT(id)
FROM `courses`
WHERE `cfu` > 10;

# studenti più di 30 anni
SELECT `name`, `date_of_birth`
FROM `students`
WHERE YEAR(CURDATE()) - YEAR(date_of_birth) > 30;

#tot students
SELECT COUNT(id)
FROM `students`
WHERE YEAR(CURDATE()) - YEAR(date_of_birth) > 30;

# corsi del primo semestre del primo anno
SELECT name, year, period
FROM `courses`
WHERE year = 1
AND period = 'I semestre';

# totale corsi
SELECT COUNT(id)
FROM `courses`
WHERE year = 1
AND period = 'I semestre';

# appelli del pomeriggio 
SELECT `course_id`, `date`, `hour`
FROM `exams`
WHERE `date` = '2020-06-20'
AND HOUR(hour) > 14;

# totale appelli
SELECT COUNT(`id`)
FROM `exams`
WHERE `date` = '2020-06-20'
AND HOUR(hour) > 14;

# corsi di laurea magistrale
SELECT `id`, `name`, `level`
FROM `degrees`
WHERE `level` = 'magistrale';

# totale corsi magistrali
SELECT COUNT(`id`)
FROM `degrees`
WHERE `level` = 'magistrale';

# elenco dipartimenti
SELECT `id`, `name`
FROM `departments`;

# totale dipartimenti
SELECT COUNT(`id`)
FROM `departments`;

# insegnanti senza numero di telefono
SELECT `id`, `name`, `surname`, `phone`
FROM `teachers`
WHERE `phone` IS NULL;

# totale insegnanti senza telefono
SELECT COUNT(`id`)
FROM `teachers`
WHERE `phone` IS NULL;

<!-- parte dei gruppi -->

# Contare quanti iscritti ci sono stati ogni anno
DESCRIBE `students`;
SELECT YEAR(`enrolment_date`) AS `year_enrolment`, COUNT(*) AS `total_students`
FROM `students`
GROUP BY YEAR(`enrolment_date`)
ORDER BY YEAR(`enrolment_date`) ASC;

# Contare gli insegnanti che hanno l'ufficio nello stesso edificio
DESCRIBE `teachers`;
SELECT `office_address`, COUNT(*) AS `count_teachers_for_office`
FROM `teachers`
GROUP BY `office_address`
ORDER BY `count_teachers_for_office` DESC;

# Calcolare la media dei voti di ogni appello d'esame
DESCRIBE `exam_student`;
SELECT `exam_id`, AVG(`vote`) AS `vote_avg`
FROM `exam_student`
GROUP BY `exam_id`
ORDER BY `exam_id` ASC;

# Contare quanti corsi di laurea ci sono per ogni dipartimento
DESCRIBE `degrees`;
SELECT `department_id`, COUNT(*) AS `degrees_courses_number`
FROM `degrees`
GROUP BY `department_id`
ORDER BY `department_id` ASC;

