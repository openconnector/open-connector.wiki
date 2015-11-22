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

4.client demo  (synchronous)  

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

5.client demo(asynchronous )

    public static void asyncRequest(){
	   ResponseCallback callback = new ResponseCallback() {
			public void onSuccess(byte[] request, byte[] buf) {
				if(buf != null && buf.length > 0){
					String str = new String(buf);
					logger.info("This content is receive from server :" + str);
				}
			}
			public void onError(byte[] request) {
				String str = new String(request);
				logger.info("error:" + str);
			}
	   };
	   long start = System.currentTimeMillis();
	   for (int i = 0; i < 10000; i++) {
		   Client.sendAsync(("this is echo test").getBytes(), 3000, callback);
	   }
	  logger.info("###################cost time=" + (System.currentTimeMillis() - start));
	}