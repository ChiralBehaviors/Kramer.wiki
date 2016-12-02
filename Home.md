Welcome to the Kramer wiki!
***
Kramer is a Java library for reactive layout of hierarchically structured data.  In particular, Kramer provides automatic layout of JSON data that you can provide a hierarchical schema.  An automatic layout control is provided that will automatically adapt to 

### Automatic layout of structured data
Rather than recapitulate the idea behind the reactive layout of Kramer, you should go read the excellent paper [Automatic Layout of Structured Hierarchical Reports](http://people.csail.mit.edu/ebakke/research/reportlayout_infovis2013.pdf).  This paper describes the underlying mechanism used by Kramer to reactively layout structured JSON.

Kramer uses JavaFX as the UI expression of the auto layout mechanism, but it's pretty independent of the underlying UI tech.  I haven't looked at how hard it will be to port to JavaScript, but assuming that the list and table models don't suck any worse than JavaFX does, there shouldn't be any problem porting.

 


