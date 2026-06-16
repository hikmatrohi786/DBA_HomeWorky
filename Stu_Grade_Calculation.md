declare

marks number;

begin

marks :=\&Enter\_vlaue\_for\_marks;

if marks>=90 then

dbms\_output.put\_line('Student pass the in grade A');

elsif marks>=75 then

dbms\_output.put\_line('Student pass the in grade **B**');

elsif marks>=60 then

dbms\_output.put\_line('Student pass the in grade C');

elsif marks>=55 then

dbms\_output.put\_line('Student pass the in grade D');

else

dbms\_output.put\_line('student filed');

end if;

end;

/



