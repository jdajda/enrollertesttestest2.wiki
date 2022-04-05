Welcome to the enrollertesttestest2 wiki!


1. Do tej pory możemy tylko listować uczestników. Dodaj endpoint który pozwoli na pobranie jednego wskazanego uczestnika. W tym celu zaimplementuj metodę `ParticipantService.findByLogin(String login)` oraz odpowiedniego endpointa w klasie `ParticipantRestController`. Poniżej kod takiego endpointa:
    ```java
    @RequestMapping(value = "/{id}", method = RequestMethod.GET)
    public ResponseEntity<?> getParticipant(@PathVariable("id") String login) {
     Participant participant = participantService.findByLogin(login);
     if (participant == null) {
         return new ResponseEntity(HttpStatus.NOT_FOUND);
     }
     return new ResponseEntity<Participant>(participant, HttpStatus.OK);
    }
    ``` 