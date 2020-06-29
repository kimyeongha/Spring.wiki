mySQL에서 rownum 만드는 3가지 
3택일 !
row
## select @:rownum 초기화
set @rownum:=0;
select @rownum:=@rownum+1, b.*
from tb1_board b

##  from @:rownum  초기화
select @rownum:=@rownum+1,b.*
 from (select @rownum:=0)as tmp , th1_board b;

## where절의 초기화
select @rownum:=@rownum+1,b.*
from th1_board b
where (@rownum:=0)=0;