- logs from BE and partly from FE are saved on MW at l_log table

      - log_cdt : date and time of insertion into the table

      - log_timestamp : date and time of creation in the source system (converted to local time zone on MW)

      - log_src : source system :
                1 - onl FE docker container

                2 - onl BE docker container

                3 - clp FE docker container

                4 - clp BE docker container

                5 - browser

                7 - MW
- last changes was made at https://github.com/HCISIS/RU_ONLINE/issues/464