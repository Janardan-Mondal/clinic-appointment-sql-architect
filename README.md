# clinic-appointment-sql-architect

## Here is my thinking as descriptions

$ Appointment ≠ Consultation
+ Appointment = booking (planned)
+ Consultation = actual visit (happened)
  
$ Not every appointment becomes a consultation
+ Could be cancelled / no-show
  
$ Tests belong to a consultation (not appointment)
+ Because doctor prescribes during visit
  
$ Reports belong to tests
+ Generated later
  
$ Payments
+ FOR consultation

## ER Diagram 
  ![ER Diagram](./diagram-export-4-8-2026-8_58_31-PM.png)
