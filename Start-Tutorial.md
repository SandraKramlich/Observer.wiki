# Observer Pattern Tutorial

## Voraussetzung

Um das Tutorial erfolgreich zu bearbeiten, wird eine IDE deiner Wahl mit Java als Programmiersprache benötigt.  
Ich arbeite mit Eclipse.

## Worum geht es in dem Tutorial?

Das Observer Pattern wird anhand einer simplen Anwendung erläutert.  
Die Anwendung soll Eingaben über den Benutzer (Main Methode) an seine Beobachter weiterleiten und die eingegebene ganze Zahl in Binär- Oktal- und Hexadezimalsystem umrechnen und anzeigen.  
Das Programm hat folgendes Klassendiagramm:  
![UML-Diagramm](https://github.com/SandraKramlich/Observer/blob/master/observer_pattern_uml_diagram.jpg)

## 1. Erzeuge alle benötigten Klassen

Zuerst starte deine IDE und erzeuge ein neues Projekt namens "Observer".  
In Eclipse: File -> New -> Java Project  
Nun kann man alle benötigten Klassen, zuerst ohne Code erzeugen (Alle Klassen des UML-Diagramms).  
In Eclipse: Jeweils immer Rechtsklick auf den src Oderner (oder das automatisch erzeugte package) -> New -> Class  
Benötigt werden folgende Klassen:  
* ObserverPatternDemo (Hier mit Main Methode erzeugen -> Beim Namen eingeben Haken setzen!)
* Subject
* Observer
* BinaryObserver
* OctalObserver
* HexaObserver

## 2. Code erzeugen
### 2.1 Subject
Die Klasse Subject beinhaltet das zu beobachtende Objekt, das bedeutet, dass der Benutzer hier Änderungen am Status hervorruft und durch die Statusänderung alle Beobachter(Observer) informiert werden.  
Dazu benötigt die Klasse folgende Attribute: 
``` 
// Liste der gespeicherten Beobachter, die bei Statusänderungen benachrichtigt werden.  
private List<Observer> observers = new ArrayList<Observer>();  
// Status, dessen Änderung weitergegeben wird.  
private int state;  
```
Sollte die IDE benötigte Imports nicht automatisch erzeugen, fügt am Anfang der Klasse unter dem package folgende Imports ein:  
```
import java.util.ArrayList;  
import java.util.List;  
```

Um einen neuen Beobachter der Liste hinzuzufügen, wird eine Anmelde Methode benötigt:  
```
/**  
 * Anmelden eines neuen Beobachters  
 * @param observer  
 */  
public void attach(Observer observer){  
	observers.add(observer);  
}  
```
In den meisten Anwendungen benötigt man ebenfalls eine Methode, um die Beobachter wieder abzumelden, in unserem Fall ist dies aber nicht nötig, da es nur ein kleines Projekt ist, um zu zeigen, wie dieses Entwurfsmuster funktioniert.  

Nun kann man sich für den Status automatisch Getter und Setter erzeugen lassen oder kurz den folgenden Code kopieren.  
In Eclipse: Source -> Generate Getters and Setters...  
Code:
```
public int getState(){  
	return this.state;  
}  

public void setState(int state){  
	this.state=state;  
}  
```

Beim Setzen des Status sollen die Beobachter benachrichtigt werden, weswegen noch folgende Codezeile ans Ende der Methode setState(int state) geschrieben wird:  
```
// Die Änderung des Status erfolgt -> Alle Beobachter werden benachrichtigt.  
notifyAllObservers();  
```
Nun muss nur noch die gerade hinzugefügte Methode implementiert werden:  
```
/**  
 * Jeder Beobachter soll seine Daten aktualisieren.  
 */  
public void notifyAllObservers(){  
	for(Observer observer: observers){  
		observer.update();  
	}  
}  
```

Hier seht ihr, dass über die gespeicherten Beobachter iteriert wird und bei jedem die Methode update() aufgerufen wird.

Nun sind wir mit dem Subject fertig und können uns die Beobachter ansehen.

### 2.2 Observer

Öffnet nun die Klasse Observer. Wie man im UML-Diagramm schön sehen kann ist diese Klasse die Oberklasse der anderen Beobachter. Sie gibt also vor, welche Methoden die Unterklassen implementieren müssen.  
Diese Klasse soll wie folgt aussehen:  
```
/**  
 * Abstrakte Klasse für alle Beobachter, um sicherzustellen,  
 * dass sie mit einem Subject gekoppelt sind und eine update-Methode haben.  
 */  
public abstract class Observer {  
	protected Subject subject;  
	public abstract void update();  
}  
```

Nun können wir uns bereits den Unterklassen widmen:
#### BinaryObserver

Die Klasse soll wie folgt aussehen:  
```
public class BinaryObserver extends Observer{  
	/**  
	 * Initialisieren des Subjects und anmelden als Beobachter dieses Subjects  
	 * @param subject  
	 */  
	public BinaryObserver(Subject subject){  
	      this.subject = subject;  
	      this.subject.attach(this);  
	   }  

	   @Override  
	   public void update() {  
	      System.out.println( "Binary String: " + Integer.toBinaryString( subject.getState() ) );   
	   }  
}  
```
Mit extends erbt diese Klasse die Observer Klasse -> Dadurch hat sie ein Subject mit dem sie gekoppelt ist und muss die Methode update() implementieren (Sieht man an @Override).  
Um einen neuen Binären Beobachter erzeugen zu können, muss das zu beobachtende Subject mitgeliefert werden -> Konstruktor  
Im Konstruktor wird das übergebene Subject dann gespeichert und der Beobachter meldet sich bei dem gespeicherten Subject an.  
In der Update Methode wird nun das Ergebnis in die Konsole geschrieben.

#### OctalObserver
Analog zum BinaryObserver:  
```
public class OctalObserver extends Observer{  
	/**  
	 * Initialisieren des Subjects und anmelden als Beobachter dieses Subjects  
	 * @param subject  
	 */  
	public OctalObserver(Subject subject){  
	      this.subject = subject;  
	      this.subject.attach(this);  
	   }  
	   @Override  
	   public void update() {  
	     System.out.println( "Octal String: " + Integer.toOctalString( subject.getState() ) );   
	   }  
}  
```

#### HexaObserver
Analog zu den anderen Unterklassen:  
```
public class HexaObserver extends Observer{  
	/**  
	 * Initialisieren des Subjects und anmelden als Beobachter dieses Subjects  
	 * @param subject  
	 */  
	public HexaObserver(Subject subject){  
	      this.subject = subject;  
	      this.subject.attach(this);  
	   }  

	   @Override  
	   public void update() {  
	      System.out.println( "Hex String: " + Integer.toHexString( subject.getState() ).toUpperCase() );   
	   }  
}  
```

### 2.3 ObserverPatternDemo
Zum Schluss möchten wir unser Entwurfsmuster testen. Dazu füllen wir die main Methode:  
Zuerst muss das zu beobachtende Subject erzeugt werden:  
```
/**  
 * Erzeuge zu beobachtendes Subject  
 */   
Subject subject = new Subject();  
```
Nun können die Beobachter erzeugt werden, die sich automatisch beim Subject anmelden:
```
/**  
 * Erzeuge Beobachter.  
 */  
   new HexaObserver(subject);  
   new OctalObserver(subject);  
   new BinaryObserver(subject);  
```

Zum Schluss möchten wir testen, indem wir zwei verschiedene Statusänderungen auslösen und die Ergebnisse in der Konsole ausgegeben werden:  
```
   /**  
    * Testen  
    */   
   System.out.println("First state change: 15");  
   subject.setState(15);  
   System.out.println("Second state change: 10");  
   subject.setState(10);  
```
Nun sind wir fertig mit erstellen des Programmcodes!

## 3. Testen
Um nun das Ergebnis zu testen, bleibt in der Demo Klasse und führt das Programm aus.  
In Eclipse: Drücken auf den grünen Play Button (Run).  
Als Ergebnis sollte nun folgendes in der Konsole ausgegeben werden:   
First state change: 15  
Hex String: F  
Octal String: 17  
Binary String: 1111  
Second state change: 10  
Hex String: A  
Octal String: 12  
Binary String: 1010  

Sollte dies erscheinen, habt ihr alles richtig gemacht!
Sollten Fehler aufgetreten sein, vergleicht euren Code mit der Zusammenfassung in Punkt 4, sollte der Fehler immer noch nicht behoben sein, meldet euch gerne!

## 4. Zusammenfassung des Codes nach Klassen sortiert:
### Subject
```
import java.util.ArrayList;
import java.util.List;

public class Subject {
	// Liste der gespeicherten Beobachter, die bei Statusänderungen benachrichtigt werden.
	private List<Observer> observers = new ArrayList<Observer>();
	// Status, dessen Änderung weitergegeben wird.
	private int state;	
	public int getState(){
		return this.state;
	}
	
	/**
	 * Die Änderung des Status erfolgt -> Alle Beobachter werden benachrichtigt.
	 */
	public void setState(int state){
		this.state=state;
		notifyAllObservers();
	}
	
	/**
	 * Anmelden eines neuen Beobachters
	 * @param observer
	 */
	public void attach(Observer observer){
		observers.add(observer);
	}
	
	/**
	 * Jeder Beobachter soll seine Daten aktualisieren.
	 */
	public void notifyAllObservers(){
		for(Observer observer: observers){
			observer.update();
		}
	}
}
```
### Observer
```
/**
 * Abstrakte Klasse für alle Beobachter, um sicherzustellen,
 * dass sie mit einem Subject gekoppelt sind und eine update-Methode haben.
 *
 */
public abstract class Observer {
	protected Subject subject;
	public abstract void update();
}
```

### BinaryObserver
```
public class BinaryObserver extends Observer{
	/**
	 * Initialisieren des Subjects und anmelden als Beobachter dieses Subjects
	 * @param subject
	 */
	public BinaryObserver(Subject subject){
	      this.subject = subject;
	      this.subject.attach(this);
	   }

	   @Override
	   public void update() {
	      System.out.println( "Binary String: " + Integer.toBinaryString( subject.getState() ) ); 
	   }
}

```

### OctalObserver
```
public class OctalObserver extends Observer{
	/**
	 * Initialisieren des Subjects und anmelden als Beobachter dieses Subjects
	 * @param subject
	 */
	public OctalObserver(Subject subject){
	      this.subject = subject;
	      this.subject.attach(this);
	   }

	   @Override
	   public void update() {
	     System.out.println( "Octal String: " + Integer.toOctalString( subject.getState() ) ); 
	   }
}
```

### HexaObserver
```
public class HexaObserver extends Observer{
	/**
	 * Initialisieren des Subjects und anmelden als Beobachter dieses Subjects
	 * @param subject
	 */
	public HexaObserver(Subject subject){
	      this.subject = subject;
	      this.subject.attach(this);
	   }

	   @Override
	   public void update() {
	      System.out.println( "Hex String: " + Integer.toHexString( subject.getState() ).toUpperCase() ); 
	   }
}
```

### ObserverPatternDemo
```
public class ObserverPatternDemo {

	public static void main(String[] args) {
		/**
		 * Erzeuge zu beobachtendes Subject
		 */
		Subject subject = new Subject();

		/**
		 * Erzeuge Beobachter.
		 */
	    new HexaObserver(subject);
	    new OctalObserver(subject);
	    new BinaryObserver(subject);

	    /**
	     * Testen
	     */
	    System.out.println("First state change: 15");	
	    subject.setState(15);
	    System.out.println("Second state change: 10");	
	    subject.setState(10);
	}

}
```