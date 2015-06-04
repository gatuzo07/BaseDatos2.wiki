/* CLASE 1. CALENTANDO MOTORES /

SET SERVEROUTPUT ON;
DECLARE
valor_saldo float;
valor_sueldo_base float;
BEGIN
valor_saldo:=0;
valor_sueldo_base:=0;
    FOR I IN 1..1000 LOOP
       IF I <=500 THEN
       valor_sueldo_base:=1000;
       valor_saldo:=2I + valor_sueldo_base;
       END IF;
       IF I>500 THEN
       valor_sueldo_base:=1200;
       valor_saldo:=2*I + valor_sueldo_base;
       END IF;
    INSERT INTO NOMINA_TRABAJADOR VALUES(I,valor_sueldo_base,valor_saldo);



END LOOP;


END;
    /