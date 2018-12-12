les requetes utilisées dans l'algorithme supposent une base MySQL de cette forme : 
                        ---------------------------
                        | Options                 |
                        | Preferences             |
                        | Repeaters               |
                        | Results                 |
                        | Students                |
                        | Teachers                |
                        ---------------------------

-----------------------------------------------------------------
|                              Students                         |
-----------------------------------------------------------------
| lastName    | varchar(64)      | YES  |     | NULL    |       |
| firstName   | varchar(64)      | YES  |     | NULL    |       |
| numEtudiant | int(10) unsigned | NO   | PRI | NULL    |       |
| mail        | varchar(128)     | NO   |     | NULL    |       |
| token       | varchar(32)      | NO   |     | NULL    |       |
| step        | varchar(12)      | NO   |     | NULL    |       |
| year        | int(10) unsigned | NO   |     | NULL    |       |
-----------------------------------------------------------------

-----------------------------------------------------------
|                           Teachers                      |
-----------------------------------------------------------
| id    | varchar(16)      | NO   | PRI | NULL    |       |
| mail  | varchar(128)     | NO   |     | NULL    |       |
| token | varchar(32)      | NO   |     | NULL    |       |
| step  | varchar(12)      | NO   | PRI | NULL    |       |
| year  | int(10) unsigned | NO   | PRI | NULL    |       |
-----------------------------------------------------------


------------------------------------------------------------------------------
|                                  Options                                   |
------------------------------------------------------------------------------
| id          | int(10) unsigned     | NO   | PRI | NULL    | auto_increment |
| intitule    | varchar(50)          | NO   |     | NULL    |                |
| description | varchar(256)         | YES  |     | NULL    |                |
| size        | smallint(5) unsigned | NO   |     | NULL    |                |
| optionGroup | smallint(5) unsigned | NO   |     | NULL    |                |
| year        | smallint(5) unsigned | NO   |     | NULL    |                |
------------------------------------------------------------------------------

-----------------------------------------------------------------
|                           Preferences                         |
-----------------------------------------------------------------
| choice      | int(10) unsigned | NO   | PRI | NULL    |       |
| optionId    | int(10) unsigned | NO   | PRI | NULL    |       |
| numEtudiant | int(10) unsigned | NO   | PRI | NULL    |       |
-----------------------------------------------------------------

-----------------------------------------------------------------
|                            Repeaters                          |
-----------------------------------------------------------------
| numEtudiant | int(10) unsigned | NO   | PRI | NULL    |       |
| optionId    | int(10) unsigned | NO   | PRI | NULL    |       |
| year        | int(10) unsigned | NO   | PRI | NULL    |       |
-----------------------------------------------------------------

-----------------------------------------------------------------
|                             Results                           |
-----------------------------------------------------------------
| numEtudiant | int(10) unsigned | NO   | PRI | NULL    |       |
| optionId    | int(10) unsigned | NO   | PRI | NULL    |       |
| year        | int(10) unsigned | NO   | PRI | NULL    |       |
-----------------------------------------------------------------

