Rapport 1:
SELECT *
FROM(SELECT UPPER(e.last_name) ||' '|| e.first_name  EMPLOYEE
FROM T_EMPLOYEE e
JOIN T_RESERVATION r
ON r.employee_id = e.employee_id
GROUP BY e.last_name, e.first_name
ORDER BY COUNT(r.reservation_id)DESC)
WHERE ROWNUM <2
/

Rapport 2:
SELECT DISTINCT UPPER(c.last_name) ||' '|| c.first_name CLIENT
FROM T_CUSTOMER c
JOIN T_RESERVATION r
ON r.buyer_id = c.customer_id
JOIN T_TICKET ti
ON ti.reservation_id = r.reservation_id
WHERE r.buyer_id != ti.customer_id
ORDER BY UPPER(c.last_name) ||' '||c.first_name
/


Rapport 3:
SELECT r.reservation_id, r.creation_date, e.last_name "Nom Employée", e.first_name "Prénom Employée", c.last_name "Nom Acheteur", c.first_name "Prénom Acheteur"
FROM t_reservation r
JOIN t_employee e
ON e.employee_id = r.employee_id
JOIN t_customer c
ON customer_id = reservation_id 
WHERE creation_date =
	(SELECT MIN(creation_date)
	FROM t_reservation)
/

Rapport 4:
SELECT UPPER(c.last_name) || ' ' || c.first_name "CLIENT", p.pass_name "NOM ABONNEMENT",
CASE
	WHEN MONTHS_BETWEEN('01/01/2012', c.pass_date) > 12 THEN 'PERIME !'
	WHEN MONTHS_BETWEEN('01/01/2012', pass_date) IS NULL THEN 'AUCUN'
	WHEN MONTHS_BETWEEN('01/01/2012', c.pass_date) < 12 THEN 'VALIDE'
END "ETAT ABONNEMENT"
FROM T_CUSTOMER c
LEFT OUTER JOIN T_PASS p
ON c.pass_id = p.pass_id
ORDER BY c.pass_date, UPPER(last_name) || ' ' || first_name
/

Rapport 5:
SELECT t.train_id " N°TRAIN ", a.city ||'(' || TO_CHAR(t.post_time, 'DD/MM/YYYY HH24:MI') || ')' || '-' || b.city || '(' || TO_CHAR(t.arrival_time, 'DD/MM/YYYY HH24:MI') || ')' "VILLE ET DATE ", t.distance " DISTANCE ", t.price "PRIX "
FROM T_TRAIN t
JOIN T_STATION a
ON t.departure_id = a.station_id
JOIN T_STATION b
ON t.arrival_id = b.station_id
ORDER BY t.train_id
/

Rapport 6:
SELECT *
FROM(SELECT COUNT(employee_id)  " NOMBRE EMPLOYES" 
    FROM T_EMPLOYEE),
    (SELECT COUNT(customer_id) " NOMBRE ACHETEURS"
    FROM T_CUSTOMER),
    (SELECT COUNT(customer_id) " NOMBRE ABONNES "
    FROM T_CUSTOMER
    WHERE pass_id IS NOT NULL
    AND ADD_MONTHS(pass_date,12) >= SYSDATE),
    (SELECT COUNT(train_id) " NOMBRE TRAINS "
    FROM T_TRAIN),
    (SELECT COUNT(station_id) " NOMBRE STATIONS "
    FROM T_STATION),
    (SELECT COUNT(reservation_id) " NOMBRE RESERVATIONS "
    FROM T_RESERVATION),
    (SELECT((SELECT COUNT(customer_id)
    from T_CUSTOMER
    WHERE ADD_MONTHS(pass_date,12)>=SYSDATE)/(SELECT COUNT(customer_id)
    FROM t_CUSTOMER)*100) " % "
    FROM (SELECT COUNT(customer_id)
    FROM T_CUSTOMER))
/

Rapport 7:
SELECT *
FROM(SELECT DISTINCT (t.train_id) "N°TRAIN" , a.city || '-' || b.city " TRAIN ", COUNT(ticket_id) " NOMBRE TICKETS "
FROM T_TRAIN t
JOIN T_STATION a
ON t.departure_id = a.station_id
JOIN T_STATION b
ON t.arrival_id = b.station_id
JOIN T_WAGON_TRAIN w
ON t.train_id=w.train_id
JOIN T_TICKET ti
ON ti.wag_tr_id = w.wag_tr_id
GROUP BY t.train_id, a.city, b.city
ORDER BY COUNT(ticket_id) DESC)
WHERE ROWNUM <6
/

Rapport 8:
SELECT UPPER(last_name) ||' '|| first_name "NOM ET PRENOM", address "ADRESSE"
FROM T_CUSTOMER 
WHERE pass_id IS NULL
ORDER BY last_name, first_name
/

Rapport 9:
SELECT a.city||'-'||b.city " TRAIN ", ROUND((distance/((arrival_time-post_time)*24)),0) || ' km/h'  " VITESSE "
FROM T_TRAIN t
JOIN T_STATION a
ON a.station_id = t.departure_id
JOIN T_STATION b
ON b.station_id = t.arrival_id
/

Rapport 10:
SELECT COUNT(c.customer_id) "NOMBRE REDUCTIONS SENIOR "
FROM T_CUSTOMER c
JOIN T_PASS p
ON p.pass_id = c.pass_id
JOIN T_RESERVATION r
ON r.buyer_id = c.customer_id
JOIN T_TICKET ti
ON ti.reservation_id = r.reservation_id
JOIN T_WAGON_TRAIN wagon_tr
ON wagon_tr.wag_tr_id = ti.wag_tr_id
JOIN T_TRAIN t
ON t.train_id = wagon_tr.wag_tr_id
WHERE p.pass_name = 'Senior' AND buy_method IS NOT NULL
AND TO_CHAR(t.post_time, 'MM/YYYY') = '04/2012'
/

Rapport 11:
SELECT train_id|| ' ' ||s.city|| '-' ||a.city "NOM DU TRAIN", COUNT(train_id), pass_name "TITRE", (t.price*discount_pct)/100 "PRIX REDUIT", (t.price*discount_we_pct)/100 "PRIX REDUIT LE WEEKEND"
FROM T_TRAIN t CROSS JOIN T_PASS p
JOIN T_STATION s
ON s.station_id=t.departure_station_id
JOIN T_STATION a
ON a.station_id=t.arrival_station_id
WHERE s.city = 'Paris' 
ORDER BY train_id
/

Rapport 12:
SELECT pass_name "Nom d'abonnements", COUNT(T_CUSTOMER.pass_id) "Nombre d'abonnements"
FROM T_PASS p JOIN T_CUSTOMER c
ON p.pass_id=c.pass_id
GROUP BY c.pass_id, pass_name
ORDER BY COUNT(c.pass_id)DESC
/

Rapport 15:
SELECT UPPER(e.last_name) || ' ' || e.first_name "NOM ET PRENOM", COUNT(r.reservation_id) "NOMBRE DE RESERVATIONS"
FROM T_EMPLOYEE e LEFT OUTER JOIN T_RESERVATION r
ON e.employee_id = r.employee_id
WHERE e.manager_id IS NOT NULL
GROUP BY manager_id, r.employee_id, e.last_name, e.first_name
ORDER BY manager_id
/

Rapport 16:
SELECT e.salary+100 " SALAIRE AUGMENTE ", e.employee_id "Num employee", UPPER(e.last_name) || ' ' || e.first_name "NOM ET PRENOM"
FROM T_EMPLOYEE e
WHERE e.employee_id = ANY
(SELECT DISTINCT empl.employee_id
FROM T_EMPLOYEE empl
JOIN T_RESERVATION r
ON r.employee_id = empl.employee_id)
/

https://l.facebook.com/l.php?u=https%3A%2F%2Fcdn.fbsbx.com%2Fv%2Ft59.2708-21%2F15334849_1309559179127686_8106390870120464384_n.rar%2FOLVoyage.rar%3Foh%3D116cdec926e6ca9eff695e44b1dbfe3e%26oe%3D5851233B%26dl%3D1&h=5AQHeZ0Hu



