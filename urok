from sqlalchemy import create_engine
from sqlalchemy import MetaData, Table, Column, Integer, String, Floats, Boolean

engine = create_engine(‘sqlite:///database.db;’)
engine.connect()
metadata = MetaData()
studrnts_table = Table(
		‘students’, 
		‘metadata’, 
		Column(’id’, Integer, primary_key = True),
		Column(’name’, String(100), nullable = False), 
		Column(’group’, String(20)), 
		Column(’gpa’, Float, default = 0.0), 
		Column(’is_active’, Boolean, default = True),
		)

metadata create_all(engine)
with engine.connect() as connector:
	something = insert(students_table).values(
			name = ‘Иванов И И’,
			group = ‘ИУ10-33’,
			gpa = 4.5,
			)
	result = connection.execute(something)
	connection.commit()
	print(f”Добавлена строка с id={result.inserted_primary_key[0]}”)

# sqlite:///relative/path/to/file.db
# sqlite:////absolute/path/to/file.db

#smt = insert(students_table)
#data = [
#{’name’=‘Petrov P P’, ‘group’=‘IU10-31’, ‘gpa’=3.8}, 
#{’name’=‘Sidorov S S’, ‘group’=‘IU10-35’, ‘gpa’=4.0},
#]
#Result = connection.execute(smt, data)
