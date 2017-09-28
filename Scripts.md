Los principales scripts del dashboard son:

### [Propagator](https://github.com/granasat/GranaSATDashboard/blob/master/propagator/propagator.js)

La clase Propator es la encargada de propagar el TLE y calcular cuando el satélite (que estamos mirando) va a pasar encima de nuestra estación base. Su funcionamiento es tal que, empieza a propagar y cuando la elevación es mayor a 0 comienza a guardar todos los datos de por donde pasa, cuando ya la elevación pasa a ser negativa coge esta información y la guarda. La salida de la clase es un array con todos los pases del satélite indicado.

### [Recordings](https://github.com/granasat/GranaSATDashboard/tree/master/recordings)

En el directorio [recordings](https://github.com/granasat/GranaSATDashboard/tree/master/recordings) es donde se guardarán todos los audios de los pases. El archivo data.json tendrá toda la información de los archivos, cuando se grabó, quien lo grabo, a que hora, etc. El script [recordings.js]() se llama justo cuando se graba el pase y es el encargado de meter toda la información en el data.json

### [Rotors](https://github.com/granasat/GranaSATDashboard/tree/master/rotors)

En este directorio se encontrarán los scripts encargados para la comunicación con los rotores. Con el objetivo de que sea lo más modular posible cada dispositivo tendrá que tener su script.

### [Sat_library](https://github.com/granasat/GranaSATDashboard/tree/master/sat_library)

Contiene todos los scripts encargador de actualizar la base de datos de satélites. Toda la información en [Sat_library](https://github.com/granasat/GranaSATDashboard/wiki/sat_library)

### [Transceivers](https://github.com/granasat/GranaSATDashboard/tree/master/transceivers)

En este directorio se encontrarán los scripts encargados para la comunicación con el transceptor de radio. El objetivo es que sea lo más modular posible con lo que para cada dispositivo tendrá que tener sus métodos propios con los que se pueda comunicar. 

### [Database](https://github.com/granasat/GranaSATDashboard/blob/master/utils/database.js)

La clase [database.js](https://github.com/granasat/GranaSATDashboard/blob/master/utils/database.js) tiene todos los métodos para comunicarse con la base de datos **MySQL**.

### [Test_database](https://github.com/granasat/GranaSATDashboard/blob/master/utils/test_database.js)

La clase [test_database.js](https://github.com/granasat/GranaSATDashboard/blob/master/utils/test_database.js) tiene todos los métodos para comunicarse con la base de datos **SQLite**.