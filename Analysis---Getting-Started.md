The June 2017 CLAS Collaboration Meeting contained a software tutorial that you can find [here](https://www.jlab.org/indico/event/222/session/4/contribution/91/material/slides/0.pdf).

## [Still in dev]: ##
### Sample code ###
The block of code below opens a file (name is stored in variable `filename`), and prints pid and px for all reconstructed particles as well as energy deposited in calorimeters for each particle and path to each scintillator hit.

```
            HipoDataSource reader = new HipoDataSource();
            reader.open(filename);

//            while (reader.hasEvent()) {
//                DataEvent event = reader.getNextEvent();
            for (int iev = 0; iev < reader.getSize(); iev++) {
                DataEvent event = reader.gotoEvent(iev);

                List<RECDataParticle> particles = RECDataParticle.getRECDataParticles(event);
                for (RECDataParticle part : particles) {
                    System.out.println(part.recParticle.pid);
                    System.out.println(part.recParticle.px);
                    for (RECCalorimeterBank recCal : part.recCalorimeters) {
                        System.out.println(recCal.energy);
                    }
                    for (RECScintillatorBank recSC : part.recScintillators) {
                        System.out.println(recSC.path);
                    }
                }
            }

            reader.close();
```

### Detailed review of used classes:
For each REC DataBank in HIPO file there is an associated REC Bank class that mirrors the bank structure. DataModel wrappers were considered but given that occasions are rare when our bank structures are changed, it makes sense to go with simple data classes/structures. Note that all members of these data classes are made immutable to make their usage safe.
The names of these classes follow simple convention such as `REC::Event` bank becomes `RECEventBank`, `REC::Scintillator` becomes `RECScintillatorBank` etc. Each data class has constructor to create one instance of data class for specified row in the DataBank amd static method to convert DataBank into the list of data classes and, e.g.:
```
  DataBank pbank = event.getBank("REC::Particle");
  for(int irow=0;irow<pbank.rows();irow++) {
    RECParticleBank part = new RECParticleBank(pbank, irow);
  }
```
or
```
  List<RECParticleBank> parts = RECParticleBank.getRECParticleBanks(pbank);
  //the size of the list is equal to pbank.rows()
```
### RECDataParticle
Additionaly `RECDataParticle` class is added to handle the relations between DataBanks. The entries from `REC::Scintillator`, `REC::Cherenkov`, `REC::Calorimeter`, `REC::ForwardTagger`, `REC::Track` are associated with entries from `REC::Particle` bank via `pindex` variable. Code below parses all these banks and return the list of `RECDataParticle` instances, one per each row in `REC::Particle` bank:
```
                List<RECDataParticle> particles = RECDataParticle.getRECDataParticles(event);
```
`RECDataParticle` class contains one instance of `RECParticleBank` class, list of `RECCalorimeterBank` instances, list of `RECScintillatorbank` instances etc. Each list can be empty if no hits in according detectors are found. These lists contain only hits associated with this particular `RECParticleBank` instance (via pindex).
Therefore to access hits for this particular particle user can simply loop over lists:
```
                for (RECDataParticle part : particles) {
                    System.out.println(part.recParticle.pid);
                    System.out.println(part.recParticle.px);
                    for (RECCalorimeterBank recCal : part.recCalorimeters) {
                        System.out.println(recCal.energy);
                    }
                    for (RECScintillatorBank recSC : part.recScintillators) {
                        System.out.println(recSC.path);
                    }
                }
```
The naming convention used in `RECDataParticle` class is simple:
```
public final class RECDataParticle {

    public Particle particle;
    public final RECParticleBank recParticle;
    public final List<RECCalorimeterBank> recCalorimeters;
    public final List<RECCherenkovBank> recCherenkovs;
    public final List<RECForwardTaggerBank> recForwardTaggers;
    public final List<RECScintillatorBank> recScintillators;
    public final List<RECTrackBank> recTracks;
```
Each list is made final and unmodifiable to ensure the original data structure. Since user often needs to change certain variables of the particle, e.g. momentum corrections, vertex corrections, the instance of `Particle` class is created named `particle`. It is initialized using the data from `RECParticleBank` class but can be changed later if/when needed. The original variables are stored in an immutable `RECParticleBank` instance `recParticle` as shown above.

Some of the banks are not associated with particles but with event, you can simply create them for each event using their constructors (as mentioned and shown above for individual particle). E.g. for `REC::Event` bank you can do:
```
    DataBank evBank = event.getBank("REC::Event");
    RECEventBank recEvBank = new RECEventBank(evBank, 0);
    System.out.println(recEvBank.STTime);
```
