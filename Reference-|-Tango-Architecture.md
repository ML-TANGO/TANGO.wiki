# TANGO Architecture

## Overall Control Flow in TANGO

Following Sequence Diagram summarize the overall control flow among containers of TANGO.

```mermaid
sequenceDiagram
    participant DC as Docker Compose
    participant PM as Project Manager
    participant LB as Labelling
    participant ANN as AutoNN
    participant CG as Code Gen
    participant GD as Deployer
    participant OD as OnDevice Deployer
    
    activate DC
    Note right of DC : Build Docker Images for Containers of TANGO
    loop TAGO container creation
        Note right of DC : Create Project Manager Container
        Note right of DC : Create Labelling Container
        Note right of DC : Create AutoNN Container
        Note right of DC : Create Code Gen Container
        Note right of DC : Create General Deployer Container
        Note right of DC : Create OnDevice Deployer Container
    end 
    deactivate DC
    
    opt Dataset Preparation
       activate LB
       Note right of LB: User defined Dataset labelling
       deactivate LB
    end

    Note right of PM: Project Setting
    activate PM
    loop
      PM->>PM: Dataset Selection
      PM->>PM: Deploy Target Selection
    end

    Note over PM, ANN: Start AutoNN
    PM->>ANN: start_autonn(user_id, prj_id, hb_period=1)  
    activate ANN

    loop Every heartbeat period
        ANN->>PM: heartbeat(from="autonn")
    end

    alt AutoNN Fail
        ANN->>PM: aborted(from="autonn")
        Note right of PM: Workflow Fails at AutoNN

    else AutoNN Success
        ANN->>PM: completed(from="autonn")
        deactivate ANN

        Note over PM, CG: Start Code Gen
        PM->>CG: start_code_gen(user_id, prj_id, hb_period=1)  
        activate CG

        loop Every heartbeat period
            CG->>PM: heartbeat(from="code_gen")
        end
   
        alt Code Gen Fail
            CG->>PM: aborted(from="code_gen")
            Note right of PM: Workflow Fails at Code Gen
        else Code Gen Success
            CG->>PM: completed(from="code_gen")
            deactivate CG

            Note over PM, GD: Start Deployment
            PM->>GD: start_deployment(user_id, proj_id, hb_period=1)
            activate GD
            
            loop Every heartbeat period
                GD->>PM: hearbeat(from="deployment")
            end
            
              alt Deployment Fail
                GD->>PM: aborted(from="deployment") 
                Note right of PM: Workflow Fails at Deployment
              else Deployment Success
                GD->>PM: completed(from="deployment")  
                deactivate GD
              end              
              Note right of PM: Complete Workflow
        end 
        deactivate PM
    end
    
```