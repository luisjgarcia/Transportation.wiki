This is the helper class I wrote to facilitate the use of Google's GSON to parse useful data from JSON replies.

```
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
*/
package crproject;
import java.util.ArrayList;

public class JsonHelper { //root data
    private ArrayList<PredictionData> data = new ArrayList<PredictionData>();

    ArrayList<PredictionData> getData(){
        return data;
    }
    
    
    /*JsonHelper(){
        String[] arrHr = time.split(":");
        this.hour = Integer.parseInt(arrHr[0]);
        this.minute = Integer.parseInt(arrHr[1]);
    }
    
      int getDepartureHour(){ 
        return hour;
    }
    
    int getDepartureMinute(){ 
        return minute;
    }
    */
    
    
 
}
 

class PredictionData{ //data array item
    DepartTimeData attributes = new DepartTimeData();
    protected String departTime;
    
    private String time;
    private int minute, hour;
    
    String getDepartTimeString(){
        departTime = attributes.getTimeSubstring();
        return departTime;
    }
       
    void setDepartureHour(){ 
        String[] arrHr = time.split(":");
        this.hour = Integer.parseInt(arrHr[0]);
        //return hour;
    }
    
    
    void setDepartureMinute(){ 
        String[] arrHr = time.split(":");
        this.minute = Integer.parseInt(arrHr[1]);
        //return minute;
    } 
    
    void setTimeString(){
     this.time = getDepartTimeString();
    }
    
    int getDepartureHour(){ 
        return hour;
    }
        
    int getDepartureMinute(){ 
        return minute;
    } 
    
    String getTimeString(){
     return time;
    }   
    
    
}


class DepartTimeData{ //attributes object
    protected String departure_time, processedDepartTime; 
    //named the same as the Json
    
    
    String getTimeSubstring(){ 
        String[] arrT = departure_time.split("T"); // clips off the stuff before "T"
        String[] arrTZ = arrT[1].split("-"); // clips off the timezone data
        processedDepartTime = arrTZ[0];
        return processedDepartTime;
    }
    
}
```