Here are listed the hard part of the book when you try to reproduce the code.

## Chapter 9
* how to use Http, Observable and Map ? in the book there is not explanation about this. For Http, i choose to add it in the index.html using the "System.config". For the Observable, i had to add : 
  * import 'rxjs/add/operator/map'; // in race.service
  * import { Observable } from 'rxjs/Rx'; // in fake.race.service