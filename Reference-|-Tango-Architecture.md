# TANGO Architecture

```mermaid
sequenceDiagram
    participant PM as Project Manager
    participant LB as Labelling
    participant ANN as AutoNN
    participant CG as Code Gen
    participant GD as Deployer
    participant OD as OnDevice Deployer
    
    PM->>ANN: start_autonn(user_id, prj_id, hb_period=1)  
    
```