**interface Callback{**
    **void callback(int param);**
**}**
public class Client implements Callback {
    public void callback(int p){
        System.out.println("Метод callback, вызванный со значением "+p);
    }
    
    void nonIfaceMeth(){
        System.out.println("Test");
    }

public class TestIface {
    public static void main(String args[]){
        Callback c = new Client();
        c.callback(100);
    }
}