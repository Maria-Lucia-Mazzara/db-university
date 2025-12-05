
# Selezionare tutti gli studenti iscritti al Corso di Laurea in Economia
SELECT 
    `students`.`name` AS `student_name`,
    `students`.`surname` AS `student_surname`,
    `degrees`.`name` AS `degree_name`
FROM `students`
JOIN `degrees` ON `degrees`.`id` = `students`.`degree_id`
WHERE `degrees`.`name` = 'Corso di Laurea in Economia';

# Selezionare tutti i Corsi di Laurea Magistrale del Dipartimento di Neuroscienze
SELECT 
    `degrees`.`name` AS `degree_name`,
    `degrees`.`level` AS `degree_level`,
    `departments`.`name` AS `department_name`
FROM `degrees`
JOIN `departments` ON `departments`.`id` = `degrees`.`department_id`
WHERE `departments`.`name` = 'Dipartimento di Neuroscienze'
  AND `degrees`.`level` = 'magistrale';

# Selezionare tutti i corsi in cui insegna Fulvio Amato (id = 44)
SELECT 
    `courses`.`name` AS `course_name`,
    `courses`.`year`,
    `courses`.`cfu`
FROM `courses`
JOIN `course_teacher` ON `course_teacher`.`course_id` = `courses`.`id`
WHERE `course_teacher`.`teacher_id` = 44;

# Selezionare tutti gli studenti con i dati relativi al corso di laurea a cui sono iscritti e il relativo dipartimento, in ordine alfabetico per cognome e nome
SELECT
    `students`.`name` AS `student_name`,
    `students`.`surname` AS `student_surname`,
    `degrees`.`name` AS `degree_name`,
    `degrees`.`level` AS `degree_level`,
    `departments`.`name` AS `department_name`
FROM `students`
JOIN `degrees` ON `degrees`.`id` = `students`.`degree_id`
JOIN `departments` ON `departments`.`id` = `degrees`.`department_id`
ORDER BY `students`.`surname` ASC, `students`.`name` ASC;

# Selezionare tutti i corsi di laurea con i relativi corsi e insegnanti
SELECT
    `degrees`.`name` AS `degree_name`,
    `courses`.`name` AS `course_name`,
    `teachers`.`name` AS `teacher_name`,
    `teachers`.`surname` AS `teacher_surname`
FROM `degrees`
JOIN `courses` ON `courses`.`degree_id` = `degrees`.`id`
JOIN `course_teacher` ON `course_teacher`.`course_id` = `courses`.`id`
JOIN `teachers` ON `teachers`.`id` = `course_teacher`.`teacher_id`
ORDER BY `degree_name`, `course_name`, `teacher_surname`, `teacher_name`;

# Selezionare tutti i docenti che insegnano nel Dipartimento di Matematica (id = 5)
SELECT 
    `teachers`.`name` AS `teacher_name`,
    `teachers`.`surname` AS `teacher_surname`
FROM `teachers`
JOIN `course_teacher` ON `course_teacher`.`teacher_id` = `teachers`.`id`
JOIN `courses` ON `courses`.`id` = `course_teacher`.`course_id`
JOIN `degrees` ON `degrees`.`id` = `courses`.`degree_id`
JOIN `departments` ON `departments`.`id` = `degrees`.`department_id`
WHERE `departments`.`id` = 5
GROUP BY `teachers`.`id`, `teachers`.`name`, `teachers`.`surname`
ORDER BY `teachers`.`surname`, `teachers`.`name`;
