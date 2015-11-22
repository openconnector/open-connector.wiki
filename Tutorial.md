1. Create connector.properties and add this file to class path. The content of this properties file is follows:    
    
        #####client#########     
        #The server list,you can config some group,such as hosts-xxxx    
        hosts-default=127.0.0.1     
        #hosts-name=192.0.0.1,192.0.0.2     
        #The connecton pool size of one host,the default value is 1     
        poolSize=1     
        #####server##########     
        #This quene is used to cache task,the default value is 2048 and this value must be 2 of integer power      
        serverQueneLength=2048     
        #There has taskWorkerThreadNum thread to process the task     
        taskWorkerThreadNum=20    
        ####client/server#######    
        port=9998    

2.Create a class(such as TaskProcessorImpl) which implements TaskProcessor interface        

3.Server demo   
   
         public class ServerDemo{    
	        public static void main(String[] args) {    
		        TaskProcessor processor = new TaskProcessorImpl();    
		        Server server = Server.getInstance();    
		        server.start(processor);    
        //		server.close();    
	        }    
        }    

4.client demo    

    public static void request(){
	   long start = System.currentTimeMillis();   
	   for (int i = 0; i < 100; i++) {
		   byte[] response = Client.send(("this is echo test").getBytes(), 3000);
		   logger.info(new String(response));
	   }
	   logger.info("cost time=" + (System.currentTimeMillis() - start));
	   //if you want close the client
	   Client.close();
    }