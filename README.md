### Отчет
Сперва создаем папку и добавляем в нее файлы текстовые.


<img width="954" height="254" alt="image" src="https://github.com/user-attachments/assets/be7ca9c9-5e90-45be-8ed3-b8f16786c89e" />


В этой папке запускаем PowerShell, открываем Docker и обновляем WSL, чтобы не было ошибок. Затем запускаем контейнеры, проверяем, что выводится необходимое.


<img width="1478" height="442" alt="Снимок экрана 2025-12-19 222929" src="https://github.com/user-attachments/assets/e1e60a3b-7997-4148-b9a1-5b315842247e" />


Теперь в браузере открываем ссылки и смотрим, работают они или нет. В итоге все верно работает.
Тестовое приложение:


 <img width="885" height="213" alt="Снимок экрана 2025-12-19 222950" src="https://github.com/user-attachments/assets/02a12f91-70ca-4b47-bc16-3235208fb5fd" />

 
Grafana:


<img width="720" height="412" alt="Снимок экрана 2025-12-19 223051" src="https://github.com/user-attachments/assets/4284a24f-7137-4122-a6f0-17a6095ba3b7" />


Prometheus:


<img width="963" height="272" alt="Снимок экрана 2025-12-19 223033" src="https://github.com/user-attachments/assets/1bc071f8-fcae-4965-9c6f-ec20cba8f1ee" />


cAdvisor:


<img width="849" height="494" alt="Снимок экрана 2025-12-19 223011" src="https://github.com/user-attachments/assets/7a99d2fd-967e-4cf1-91cb-3fc9e3f05869" />


Теперь заходим с логином и паролем ы Графану и добавляем Prometheus как Data Source 


<img width="1292" height="666" alt="Снимок экрана 2025-12-19 224057" src="https://github.com/user-attachments/assets/d8a78c2a-7da6-4a4c-a40f-dc4a96b68299" />


Затем создаем первый дашборд, у которого заполняем PromQL-запрос (CPU) и время-последние 5 минут. Получаем график:


<img width="1278" height="663" alt="Снимок экрана 2025-12-19 232338" src="https://github.com/user-attachments/assets/8979352e-d3d2-4ff4-bbf2-7ba5bcd7fa6b" />


Так же создаем и второй дашборд с графиком:


<img width="1289" height="652" alt="Снимок экрана 2025-12-19 233436" src="https://github.com/user-attachments/assets/c0220dbf-88a7-4583-921c-2e256737653e" />


Теперь в командной строке создаем нагрузку и посмотрим, как меняются графики


<img width="1263" height="604" alt="Снимок экрана 2025-12-19 234349" src="https://github.com/user-attachments/assets/dab8dd90-7422-4121-acb4-0df4c5928d92" />


<img width="965" height="513" alt="Снимок экрана 2025-12-19 234637" src="https://github.com/user-attachments/assets/4fe6d50e-8c50-4c36-a414-23eefb4943e8" />


На восстановление после нагрузки у меня ушло примерно 5 минут. 


Также можем заметить, что изменения происходили и в Prometheus


<img width="1898" height="457" alt="Снимок экрана 2025-12-19 234902" src="https://github.com/user-attachments/assets/e2d6224a-bd00-4362-8927-fd60c90505af" />


Прилагаю картинку с движущимися графиками в cAdvisor


<img width="939" height="470" alt="Снимок экрана 2025-12-19 235344" src="https://github.com/user-attachments/assets/681959aa-8ad4-4ea0-925c-dd74b9b61f3a" />

