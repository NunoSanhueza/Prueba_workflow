# Prueba_workflow

**añadido v.1**: Se agrego la instalacion de pytest:
            - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install pytest
          # Si tienes un archivo requirements.txt, descomenta la siguiente línea:
          # pip install -r requirements.txt
          
#Aún hay errores a la hora de ejecutar el pytest debido a que function.py tiene errores de logica
            FAILED test_functions.py::test_add_numbers - AssertionError: assert '5' == 5
             +  where '5' = add(2, 3)
            FAILED test_functions.py::test_divide_numbers - assert 3.3333333333333335 == 5
             +  where 3.3333333333333335 = divide(10, 2)
            FAILED test_functions.py::test_get_valid_element - assert 3 == 2
             +  where 3 = get_element([1, 2, 3], 1)
            FAILED test_functions.py::test_convert_valid_integer - AssertionError: assert 5.5 == 5
             +  where 5.5 = convert_to_integer('5.5')


**anadido v2**: se solucionaron errores en functions.py

**corregido**: def add entregaba un str
               def divide sumaba +1 el denominador
               def get_element sumaba +1 el index
               def convert_to_integer devolvia un float no un int
            
**anadido v2**: se solucionaron errores en functions.py

**corregido**: def add entregaba un str
               def divide sumaba +1 el denominador
               def get_element sumaba +1 el index
               def convert_to_integer devolvia un float no un int
            
            ![alt text](image.png)

 