# Процедури

```sql
CREATE PROCEDURE [IF NOT EXISTS] sp_name ([proc_parameter[,...]]) routine_body;
```

```sql
[IN | OUT | INOUT] parameter_name datatype[(length)]
```

```sql
DELIMITER $$

CREATE PROCEDURE GetStudentByName(
 IN student_name VARCHAR(255)
)
BEGIN
 SELECT *
 FROM student
 WHERE s_name = student_name;
END $$

DELIMITER ;
```

```sql
DELIMITER $$

CREATE PROCEDURE GetClassSize(
 IN class INT,
 OUT size INT
)
BEGIN
 SELECT COUNT(*)
 INTO size
 FROM student
 WHERE s_number LIKE CONCAT(class,'%');
END$$

DELIMITER ;
```

```sql
CALL GetClassSize(205,@size);

SELECT @size;
```

```sql
DELIMITER $$

CREATE PROCEDURE SetCounter(
 INOUT counter INT,
 IN inc INT
)
BEGIN
 SET counter = counter + inc;
END$$

DELIMITER ;
```

```sql
SET @counter = 1;
CALL SetCounter(@counter,1); -- 2
CALL SetCounter(@counter,1); -- 3
CALL SetCounter(@counter,5); -- 8
SELECT @counter; -- 8
```

```sql
DELIMITER $$

CREATE PROCEDURE GetStudentGradeStatus(
 IN s_number INT,
 OUT gradeStatus VARCHAR(20))
 BEGIN
  DECLARE gpa DECIMAL DEFAULT 0;
  SELECT 
  AVG(g_value)
 INTO gpa FROM
     student s
         JOIN
     grade g ON s.s_number = g.s_number
 WHERE
     s.s_number = s_number;
 
 IF gpa > 5.5 THEN
  SET gradeStatus = 'SCHOLARSHIP';
 ELSEIF gpa < 3 THEN
  SET gradeStatus = 'FAILING';
 ELSE
  SET gradeStatus = 'REGULAR';
 END IF;
END $$

DELIMITER ;
```
