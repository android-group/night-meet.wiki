**добавление пользователя**
(POST)   account?user_id=<текущий пользователь>
 
exempli gratia: 
`{`
  `result:"ok"`
`}`

----------------------------------------
 
**поиск пользователя**
(GET)    search?user_id=<текущий пользователь>&count=<количество>
 
exempli gratia: 
`{`
  `users:[id,id,id]`
`}`
 
----------------------------------------
 
**нажатие кнопки**
(POST)   submit?user_id=<текущий пользователь>&relationship_type=<int>
 
                            type: 1 - love
                                  2 - hate
                                 
exempli gratia: 
{
  result:"ok"
}
 
-----------------------------------------
 
**получить симпатии**
(GET)     sympathy?user_id=<текущий пользователь>&is_viewed=<boolean>
type:
1 - is_show
2 - is_now_show
 
exempli gratia: 
`{`
 `users:[id,id,id]`
`}`
   
-----------------------------------------
**изменение статуса**
(PUT)     sympathy?user_id=<текущий пользователь>&is_viewed=<boolean>
 
exempli gratia: 
`{`
   `result:"ok"`
`}`
