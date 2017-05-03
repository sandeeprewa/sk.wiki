
    
SQL> desc STUDENT_REGISTRATION_RECORD
 Name                                      Null?    Type
 ----------------------------------------- -------- ----------------------------
 REGISTRATION_ID                           NOT NULL NUMBER(19)
 FATHER_IMAGE_LOCATION                              VARCHAR2(255 CHAR)
 MOTHER_IMAGE_LOCATION                              VARCHAR2(255 CHAR)
 STATUS                                             VARCHAR2(255 CHAR)
 STUDENT_IMAGE_LOCATION                             VARCHAR2(255 CHAR)
 TIMESTAMP                                          DATE

SQL> desc STUDENT_DETAIL_TABLE;
 Name                                      Null?    Type
 ----------------------------------------- -------- ----------------------------
 STUDENT_DETAIL_ID                         NOT NULL NUMBER(19)
 ADHAARCARDNUMBER                                   VARCHAR2(255 CHAR)
 AGE                                                VARCHAR2(255 CHAR)
 BLOODGROUP                                         VARCHAR2(255 CHAR)
 CATEGORY                                           VARCHAR2(255 CHAR)
 DATE_OF_BIRTH                                      VARCHAR2(255 CHAR)
 DISABILITY                                         VARCHAR2(255 CHAR)
 EMAIL                                              VARCHAR2(255 CHAR)
 FIRST_NAME                                         VARCHAR2(255 CHAR)
 GENDER                                             VARCHAR2(255 CHAR)
 LAST_NAME                                          VARCHAR2(255 CHAR)
 MIDDLE_NAME                                        VARCHAR2(255 CHAR)
 MOBILE_NUMBER                                      VARCHAR2(255 CHAR)
 NATIONALITY                                        VARCHAR2(255 CHAR)
 RELIGION                                           VARCHAR2(255 CHAR)
 REGISTRATION_ID                                    NUMBER(19)

SQL> desc ADDRESS_TABLE;
 Name                                      Null?    Type
 ----------------------------------------- -------- ----------------------------
 ADDRESS_ID                                NOT NULL NUMBER(19)
 ADDRESS_DETAILS                                    VARCHAR2(255 CHAR)
 CITY                                               VARCHAR2(255 CHAR)
 COUNTRY                                            NUMBER(10)
 HOUSE_NUMBER                                       VARCHAR2(255 CHAR)
 PIN_NUMBER                                         VARCHAR2(255 CHAR)
 STATE                                              NUMBER(10)
 VILLAGE                                            VARCHAR2(255 CHAR)
 STUDENT_ID                                         NUMBER(19)

SQL> desc PREVIOUS_EDUCATION_DETAIL;
 Name                                      Null?    Type
 ----------------------------------------- -------- ----------------------------
 EDUCATION_DETAIL_ID                       NOT NULL NUMBER(19)
 PREVIOUS_CLASS_PERCENTAGE                          VARCHAR2(255 CHAR)
 PREVIOUS_SCHOOL_ADDRESS                            VARCHAR2(255 CHAR)
 PREVIOUS_SCHOOL_CLASS                              VARCHAR2(255 CHAR)
 PREVIOUS_SCHOOL_NAME                               VARCHAR2(255 CHAR)
 STUDENT_ID                                         NUMBER(19)

SQL> desc CURRENT_CLASS;
 Name                                      Null?    Type
 ----------------------------------------- -------- ----------------------------
 CURRENT_CLASS_ID                          NOT NULL NUMBER(19)
 CURRENT_CLASS                                      VARCHAR2(255 CHAR)
 CURRENT_SCHOOL                                     VARCHAR2(255 CHAR)
 STUDENT_ID                                         NUMBER(19)

SQL> desc PARENT_DETAIL_TABLE;
 Name                                      Null?    Type
 ----------------------------------------- -------- ----------------------------
 PARENT_DETAIL_ID                          NOT NULL NUMBER(19)
 FATHEREMAIL                                        VARCHAR2(255 CHAR)
 FATHERMOBILENUMBER                                 VARCHAR2(255 CHAR)
 FATHERNAME                                         VARCHAR2(255 CHAR)
 FATHEROCCUPATION                                   VARCHAR2(255 CHAR)
 MOTHEREMAIL                                        VARCHAR2(255 CHAR)
 MOTHERMOBILENUMBER                                 VARCHAR2(255 CHAR)
 MOTHERNAME                                         VARCHAR2(255 CHAR)
 MOTHEROCCUPATION                                   VARCHAR2(255 CHAR)
 STUDENT_ID                                         NUMBER(19)
   