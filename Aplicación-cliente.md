## Primero creamos la interfaz que constará de los siguientes elementos: 
1. Campos en los que introducir el mensaje, nuestro alias y la ip del destinatario del mensaje. 
2. El area de texto en la que leemos el chat.
3. Y el botón de enviar que dispara la acción. 
~~~
private JTextField campo1, nick, ip;
private JTextArea campochat; 
private JButton miboton;
~~~

### Creamos la ventana que contendrá los elementos visuales
~~~
/** Ventana de la aplicación Cliente. */
class MarcoCliente extends JFrame{
	
	public MarcoCliente(){
		
                /** Posición respecto la pantalla x - y, ancho y alto de la ventana */
		setBounds(600,300,280,350);
				
                LaminaMarcoCliente milamina = new LaminaMarcoCliente();
		
		add(milamina);
		
		setVisible(true);
	}	
}
~~~

### Creamos la lámina que a su vez contiene los elementos visuales, cuya instancia encontramos en el paso anterior:
~~~
/** Nuestro contenedor de componentes de interfaz gráfica, 
 * que añadimos a nuestro frame JFrame */
class LaminaMarcoCliente extends JPanel implements Runnable {
	
	public LaminaMarcoCliente(){
		
		// Campo de texto en el que aparece el usuario actual.
		nick = new JTextField(5);
		add(nick);
	
		JLabel texto = new JLabel("-CHAT-");
		add(texto);
		
		// Campo de texto en el que especificamos la dirección ip de la persona 
                // con la que queremos chatear.
		ip = new JTextField(8);
		add(ip);
		
		campochat = new JTextArea(12, 20);
		add(campochat);
		
		campo1=new JTextField(20);
		add(campo1);		
	
		miboton=new JButton("Enviar");
		
		/** Implementación de la lógica de la aplicación en la lámina. */
		EnviaTexto miEvento = new EnviaTexto();
		miboton.addActionListener(miEvento);
		
		add(miboton);
		
		/**  */
		Thread mihilo = new Thread(this);
		mihilo.start();
	}
~~~
### Implementamos la clase de la acción al pulsar el botón, cuya instancia vemos en el paso anterior 

~~~
private class EnviaTexto implements ActionListener{

		//Vamos a crear un Socket dentro de la accion ActionPerformed: 
		// al pulsar el boton, envie el contenido
		@Override
		public void actionPerformed(ActionEvent e) {
			
			/* Con esto también veremos en el chat lo que nosotros vamos escribiendo **/
			campochat.append("\n Yo: " + campo1.getText());
			
			//En este bloque del try preparamos la aplicacion de cliente para que mande los datos
			try {
				//Utilizamos nuestra IP si queremos que se ejecute en local y el puerto, en este caso 9999
				Socket miSocket = new Socket("192.168.99.1", 9999);
				
				// Empaquetamos los datos que han escrito en el Cliente, creamo el Objeto
				PaqueteEnvio datos = new PaqueteEnvio();
				
				// Pasamos lo que hay dentro del cuadro de texto 
				datos.setNick(nick.getText());
				datos.setMensaje(campo1.getText());
				datos.setIp(ip.getText());
				
				/* Creamos un flujo de salida para enviar los datos por la red */
				ObjectOutputStream paquete_datos = new ObjectOutputStream(miSocket.getOutputStream());
				
				paquete_datos.writeObject(datos);
				
				miSocket.close();
				
				/**Creamos un flujo de salida de datos
				DataOutputStream flujoSalida = new DataOutputStream(miSocket.getOutputStream());
				
				flujoSalida.writeUTF(campo1.getText());
				
				flujoSalida.close();*/
				
			} catch (UnknownHostException e1) {
				// TODO Auto-generated catch block
				e1.printStackTrace();
				
			} catch (IOException e1) {
				
				System.out.println(e1.getMessage());
			}
				
		}		
				
	}
~~~
### Hemos implementado la Interfaz Runnable en la clase principal LaminaMarcoCliente, con lo cual implementamos el método run() que será el que se encargue de mantener la aplicación cliente siempre a la escucha de nuevos mensajes que podamos recibir: 

~~~
         /* Dentro de este método run es donde implementamos el código para que esta 
          * clase esté permanentemente a la escucha. 
	  */
	@Override
	public void run() {
		
		try {
			/***/
			ServerSocket servidorCliente = new ServerSocket(9090);
			
			/* Canal por el que recibe la informacion */
			Socket cliente;
			PaqueteEnvio paqueteRecibido;
			
			while(true) {
				
				cliente = servidorCliente.accept();
				ObjectInputStream flujoentrada = new ObjectInputStream(cliente.getInputStream());
				
				/** Parseamos porque readPbject nos devuelve un objeto genérico */
				paqueteRecibido = (PaqueteEnvio) flujoentrada.readObject();
				
				campochat.append("\n" + paqueteRecibido.getNick() + ": " + paqueteRecibido.getMensaje());
			}
			
		} catch(Exception e) {
			System.out.println(e.getMessage());
		}
		
	}
~~~
### Clase en la que almacenamos los datos que almacenamos desde los elementos de la interfaz y la Serializamos para poder mandar el Objeto a través de la red.  
~~~
/** Esta clase encapsula las tres caracteristicas que enviamos al Servidor 
 * Todas las instancias de esta clase van a ser capaces de convertirse en bytes y enviarse por la red. */
class PaqueteEnvio implements Serializable {
	
	private static final long serialVersionUID = 1L;
	private String nick, ip, mensaje;

	public String getNick() {
		return nick;
	}

	public void setNick(String nick) {
		this.nick = nick;
	}

	public String getIp() {
		return ip;
	}

	public void setIp(String ip) {
		this.ip = ip;
	}

	public String getMensaje() {
		return mensaje;
	}

	public void setMensaje(String mensaje) {
		this.mensaje = mensaje;
	}
	
}
~~~




