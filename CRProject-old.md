Source code to communicate with MBTA web API and display in a JavaFX GUI interface. Uses Google's GSON and a helper class to assist in parsing useful information from JSON. From project in Fall 2019.

```
package crproject;

import java.net.*;
import java.io.*;
import java.util.*;
import java.time.*;
import javafx.application.Application;
import javafx.scene.Scene;
import javafx.scene.control.Button;
import javafx.stage.Stage;
import javafx.scene.layout.StackPane;
import javafx.scene.control.ContentDisplay;
import javafx.scene.control.Label;
import javafx.scene.image.Image;
import javafx.scene.image.ImageView;
import java.util.Timer;
import java.util.TimerTask;
import javafx.event.ActionEvent;
import javafx.event.EventHandler;
import javafx.scene.text.Font;
import javafx.scene.image.Image;
import javafx.scene.image.ImageView;

// for the line in the middle...
import javafx.scene.paint.Color;
import javafx.scene.shape.Line;
// end line imports

import com.google.gson.*;



public class CRProject extends Application {
    
    public static Label currentTime = new Label();
    public static JsonHelper todayListIN;
    public static JsonHelper tomorrowListIN;
    public static int bestIndexIN;
    public static int secondBestIndexIN;

        @Override 
        public void start(Stage primaryStage) throws IOException{
                        
            int cHour, cMinute, cSecond;
            LocalTime curTime = LocalTime.now();
            cHour = curTime.getHour();
            cMinute = curTime.getMinute();
            cSecond = curTime.getSecond();
            
            
        // imported data from main          
            int bestHoursINBOUND = todayListIN.getData().get(bestIndexIN).getDepartureHour();
            int bestMinutesINBOUND = todayListIN.getData().get(bestIndexIN).getDepartureHour();
            
            if(cHour < bestHoursINBOUND){
                bestMinutesINBOUND += (bestHoursINBOUND - cHour) * 60;
            }
            
            
            
        // photo stuff       
            Image trainPic = 
                //new Image("file:\\Users\\ct-d117\\Downloads\\Semester Project\\CROPPEDhaverhillTrainTHUMBNAIL.jpg");
                  new Image("file:\\Users\\ct-d117\\Downloads\\Semester Project\\CROPPEDhaverhillTrain.jpg");
            ImageView trainPicView = new ImageView(trainPic);
            trainPicView.setFitWidth(230);
            trainPicView.setFitHeight(268);
                             
            Image mbtaLogo = 
                new Image("file:\\Users\\ct-d117\\Downloads\\Semester Project\\mbtaLogo.jpg");
            ImageView mbtaLogoView = new ImageView(mbtaLogo);
            mbtaLogoView.setFitWidth(125);
            mbtaLogoView.setFitHeight(125);
            
            Image bhccLogo = 
                new Image("file:\\Users\\ct-d117\\Downloads\\Semester Project\\bhccLogo.jpg");
            ImageView bhccLogoView = new ImageView(bhccLogo);
                        
        // end photo stuff
        // dividing line stuff
            Line line1 = new Line(-100,10,100,10);
            line1.setTranslateX(0);
            line1.setTranslateY(150);
        // end dividing line stuff
        
            Timer timer = new Timer();

            
            
            // set custom fonts/sizes
            Font titleFont = new Font("Tahoma", 28);
            Font timeFont = new Font("Tahoma", 22);
            Font basicFont = new Font("Tahoma", 18);
            
            Label appName = new Label("CR-Haverhill Line Tracker App");
            appName.setFont(titleFont);
            
            //Label currentTime = new Label(/*getTimeLabels()*/);
            //getTimeLabels(currentTime);
            //currentTime.setText(getTimeLabels());
            
            getTimeLabels();
            Label nextTrainIn = new Label(String.format("       Next train to Boston:     %02d minutes", bestMinutesINBOUND));
            Label secTrainIn = new Label(String.format("    Second train to Boston:     %02d minutes", cMinute));
            Label nextTrainOut = new Label(String.format("   Next train to Wakefield:     %02d minutes", cMinute));
            Label secTrainOut = new Label(String.format("Second train to Wakefield:     %02d minutes", cMinute));
            
            nextTrainIn.setFont(basicFont);
            secTrainIn.setFont(basicFont);
            nextTrainOut.setFont(basicFont);
            secTrainOut.setFont(basicFont);
            
            currentTime.setFont(timeFont);
            
            Button btStart = new Button("Start");
            Button btStop = new Button("Stop");
            Button btExit = new Button("Exit");
            
            btStart.setTranslateX(-100);
            btStart.setTranslateY(375);
            btStop.setTranslateX(0);
            btStop.setTranslateY(375);
            btExit.setTranslateX(100);
            btExit.setTranslateY(375);
            
            appName.setTranslateX(0);
            appName.setTranslateY(-100);
            currentTime.setTranslateX(0);
            currentTime.setTranslateY(-50);
            
            nextTrainIn.setTranslateX(0);
            nextTrainIn.setTranslateY(50);
            secTrainIn.setTranslateX(0);
            secTrainIn.setTranslateY(100);
            nextTrainOut.setTranslateX(0);
            nextTrainOut.setTranslateY(200);
            secTrainOut.setTranslateX(0);
            secTrainOut.setTranslateY(250);
            
            trainPicView.setTranslateX(-150);
            trainPicView.setTranslateY(-300);
            mbtaLogoView.setTranslateX(100);
            mbtaLogoView.setTranslateY(-250);
            bhccLogoView.setTranslateX(100);
            bhccLogoView.setTranslateY(-385);
            
            StackPane pane = new StackPane();
            pane.getChildren().add(btStart);
            pane.getChildren().add(btStop);
            pane.getChildren().add(btExit);
            pane.getChildren().add(appName);
            pane.getChildren().add(currentTime);
            pane.getChildren().add(nextTrainIn);
            pane.getChildren().add(secTrainIn);
            pane.getChildren().add(nextTrainOut);
            pane.getChildren().add(secTrainOut);
            pane.getChildren().add(trainPicView);
            pane.getChildren().add(mbtaLogoView);
            pane.getChildren().add(bhccLogoView);
            pane.getChildren().add(line1);
            
            
          /*  EventHandler<ActionEvent> handler = e->{
                if(btStart.isSelected()){
                    timer.start();
                }
                else if(btStop.isSelected()){
                    timer.stop();
                }
                else if(btExit.isSelected()){
                    exit(0);
                }
            };*/
          
            
            btStart.setOnAction(e->timer.schedule(new RefreshTask(),1000,1000));// timer.restart() or timer.start()
            btStop.setOnAction(e->timer.cancel());
            btExit.setOnAction(e->System.exit(0));
            
                        
            Scene scene = new Scene(pane, 600, 950);
            primaryStage.setTitle("CR- Haverhill Line");
            primaryStage.setScene(scene);
            primaryStage.show();
            }
        
        
        
        
    class RefreshTask extends TimerTask {
        @Override
        public void run() {
            //currentTime.setText(getTimeLabels());
            CRProject.getTimeLabels();
        }
    }
            
        
    
    
    public static void main(String[] args) throws Exception{ 
        // TODO code application logic here
        // HttpURLConnection
        //String urlReply, urlQueryF = "https://dog.ceo/api/breeds/image/random";
        /*String str = "https://api-v3.mbta.com/schedules/?filter[route]=CR-Haverhill&filter[stop]=Wakefield&filter[direction_id]=Inbound&include=prediction,route&sort=departure_time";
        //String strConcat = "&filter[date]=2019-04-15&filter[min_time]=18:00"
        LocalDate date = LocalDate.now();
        LocalTime time = LocalTime.now();
        
        int year, month, day, hour, minute;
        year = date.getYear();
        month = date.getMonthValue();
        day = date.getDayOfMonth();
        hour = time.getHour();
        minute = time.getMinute();
        
        
        //String.format("%0d", month);
        String datePiece = String.format("&filter[date]=%4d-%02d-%02d",year, month, day);
        String timePiece = String.format("&filter[min_time]=%2d:%2d", hour, minute);
        
        
        // HttpURLConnection
        //String urlReply, urlQueryF = "https://dog.ceo/api/breeds/image/random";
        URL urlQueryS = new URL(urlQueryF);
        
        URLConnection connectedURL = urlQueryS.openConnection();
        
        connectedURL.connect();
                
        InputStream DOGS = connectedURL.getInputStream();*/
        //System.out.println(str + datePiece + timePiece);
        
                // <imported from main> // inbound direction id is 0, 
        String str = "https://api-v3.mbta.com/schedules/?filter[route]=CR-Haverhill&filter[stop]=Wakefield&filter[direction_id]=1&include=prediction,route&sort=departure_time";
        
        LocalDate date = LocalDate.now();
        LocalTime time = LocalTime.now();
        
        int year, month, day, hour, minute;
        year = date.getYear();
        month = date.getMonthValue();
        day = date.getDayOfMonth();
        hour = time.getHour();
        minute = time.getMinute();
        
        
        //String.format("%0d", month);
        String datePiece = String.format("&filter[date]=%4d-%02d-%02d",year, month, day);
        String timePiece = String.format("&filter[min_time]=%02d:%02d", hour, minute);
        // </end imported from main pt 1>
        
        // <imported from main pt2>
         /*// HttpURLConnection
        //String urlReply, urlQueryF = "https://dog.ceo/api/breeds/image/random";
        URL urlQueryS = new URL(urlQueryF);
        
        URLConnection connectedURL = urlQueryS.openConnection();
        
        connectedURL.connect();
                
        InputStream DOGS = connectedURL.getInputStream();*/
        //System.out.println(str + datePiece + timePiece);
        
        // </import from main pt2>
        
        
        URL url = new URL(str + datePiece + timePiece);

URLConnection urlConnection = url.openConnection();
//InputStream input = urlConnection.getInputStream();
BufferedReader input = new BufferedReader(new 
        InputStreamReader(urlConnection.getInputStream()));
String data = input.readLine();
Gson gson = new Gson(); // 4/29/19
//ArrayList<JsonHelper> list = new ArrayList<JsonHelper>();
JsonHelper crData = gson.fromJson(data,JsonHelper.class);


for(int x = 0; x < crData.getData().size(); x++){
    // crData.getData().get(x).setTimeString();
    crData.getData().get(x).setTimeString();
    crData.getData().get(x).setDepartureHour();
    crData.getData().get(x).setDepartureMinute();
}

// declare stuff in case it's needed for a TOMORROW object
boolean isTomorrowOne = false, isTomorrowBoth = false;
int TOMORROWday = day, TOMORROWmonth = month;
String TOMORROWdatePiece; 
String TOMORROWtimePiece; 
URL urlTOMORROWinbound;
URLConnection urlConnectionTOMORROWin;
BufferedReader inputTOMORROWin; 
String dataTOMORROWin; 
Gson gsonTOMORROWin; 
JsonHelper crDataTOMORROWin = crData;


int tempBestMatchIndex = crData.getData().size()-2, temp2ndBestMatchIndex = tempBestMatchIndex; // keep track of closest item
if(crData.getData().size() >= 2){
    for(int i= crData.getData().size() -1; i > 0 ; i--){
        if(hour <= crData.getData().get(i).getDepartureHour()){
            if(minute <= crData.getData().get(i).getDepartureMinute()){
                temp2ndBestMatchIndex = tempBestMatchIndex;
                tempBestMatchIndex = i;         
            }
        }
    }
    //System.out.println();
    System.out.println("BEST: " + crData.getData().get(tempBestMatchIndex).getTimeString());
    System.out.println("2nd BEST: " + crData.getData().get(temp2ndBestMatchIndex).getTimeString() );
}
  //  System.out.println(crData.getData().get(i).getTimeString());

else if(crData.getData().size() < 2){

   // if(crData.getData().size() == 0){
        if(month != 12 && day != 31){
            if((month == 1 || month == 3 || month == 5 || month == 7 
              || month == 8 || month == 10 || month == 12) && day < 31){
                TOMORROWday = day + 1;
                TOMORROWmonth = month;
            }
            else if((month == 1 || month == 3 || month == 5 || month == 7 
              || month == 8 || month == 10 || month == 12) && day == 31){
                TOMORROWday = 01;
                
                if(month != 12)
                    TOMORROWmonth = month + 1;
                else
                    TOMORROWmonth = 1;
            }
            else if((month == 4 || month == 6 || month == 9 || month == 11) 
                    && day < 30){
                TOMORROWday = day + 1;
                TOMORROWmonth = month;
            }
            else if((month == 4 || month == 6 || month == 9 || month == 11) 
                    && day == 30){
                TOMORROWday = 1;
                TOMORROWmonth = month + 1;
            }
            else if((month == 2) && day < 28){
                TOMORROWday = day + 1;
                TOMORROWmonth = month;
            }
            else if((month == 2) && day == 28){
                TOMORROWday = 1;
                TOMORROWmonth = month + 1;
            }
            
            TOMORROWdatePiece = String.format("&filter[date]=%4d-%02d-%02d",year, TOMORROWmonth, TOMORROWday);
            TOMORROWtimePiece = String.format("&filter[min_time]=%02d:%02d", 0, 0);
            urlTOMORROWinbound = new URL(str + TOMORROWdatePiece + TOMORROWtimePiece);
            urlConnectionTOMORROWin = urlTOMORROWinbound.openConnection();
            inputTOMORROWin = new BufferedReader(new InputStreamReader(urlConnectionTOMORROWin.getInputStream()));
            dataTOMORROWin = input.readLine();
            gsonTOMORROWin = new Gson(); //added 4/29/19
            crDataTOMORROWin = gson.fromJson(dataTOMORROWin,JsonHelper.class);
        

        
            if(crData.getData().size() == 1){
                temp2ndBestMatchIndex = 0;
                tempBestMatchIndex = 0;   
                isTomorrowOne = true;
                
            }
            else if(crData.getData().size() < 1){
                temp2ndBestMatchIndex = 1;
                tempBestMatchIndex = 0; 
                isTomorrowBoth = true;
            }
            
}
        

        
        
    }
    todayListIN = crData;
    tomorrowListIN = crDataTOMORROWin;
    bestIndexIN = tempBestMatchIndex;
    secondBestIndexIN = temp2ndBestMatchIndex;
    
    
System.out.println("BEST: " + ( isTomorrowBoth ? crDataTOMORROWin.getData().get(tempBestMatchIndex).getTimeString() : crData.getData().get(tempBestMatchIndex).getTimeString()) );
System.out.println("2nd BEST: " + ( isTomorrowOne || isTomorrowBoth ? crDataTOMORROWin.getData().get(temp2ndBestMatchIndex).getTimeString() : crData.getData().get(temp2ndBestMatchIndex).getTimeString()) );






//System.out.println(crData.getTimeString() +"\n" + crData.getDepartureHour() +"\n" + crData.getDepartureMinute());

//int data = input.read();
//
/*
while(data != -1){
    System.out.print((char) data);
    data = input.read();
}*/
input.close();
        


Application.launch(args);
       
    }
    
    static void getTimeLabels(/*Label cur*/){
        int cHour, cMinute, cSecond;
            LocalTime curTime = LocalTime.now();
            cHour = curTime.getHour();
            cMinute = curTime.getMinute();
            cSecond = curTime.getSecond();
            //cur.setText(String.format("Current Time:\t %2d:%2d:%2d", cHour, cMinute, cSecond));
            //return (String.format("Current Time:\t %2d:%2d:%2d", cHour, cMinute, cSecond));
            //return "Test";
            CRProject.currentTime.setText(String.format("Current Time:\t %02d:%02d:%02d", cHour, cMinute, cSecond));
    }
}
```