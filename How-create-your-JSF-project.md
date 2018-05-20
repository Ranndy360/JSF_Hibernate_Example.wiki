## Step to set up our project:
1. New project
2. Check JSF and Hibernate as a framework
3. Hibernate > <kbd>New Data Base Conection</kbd> > Select your DB > Test Conection and Finish
4. Add JAR to Project: mysql-conection, primefaces
5. Add Hibernate > <kbd>Hibernate Reverse Engineering Wizard</kbd>
6. Add Hibernate > <kbd>HibernateUtil.java</kbd>
7. Add Hibernate > <kbd>Hibernate Mapping Files and POJO's from DataBase</kbd> > Select tables from your DB

## Make a CRUD (Create, Read, Update, Delete)
**sv.com.p4.dao**
* New Interface > Name: tablaDao 

**sv.com.p4.pojo**
* New Class > Name: tabla > implements tablaDao

**sv.com.p4.bean**
* JavaServer Faces > JSF Managed Bean  > Name: tablaBean , Scope: view