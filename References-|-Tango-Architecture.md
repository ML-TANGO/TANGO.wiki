# TANGO Architecture

## Introduction 

TANGO (**T**aget **A**daptive **N**o Code Nueral Network **G**eneration and **O**peration framework) is for novices on machine learning and deep learning area.
It aims to provide easy and no code based AI application build tool for novices who have some datasets but how to utilize them for AI application.
It is based on MSA (Mircro Service Architecture) technology, especially Docker containers.

## Containers in TANGO

In TANGO, there is two types of container:
* A Main Container : Project Manager, which coordinates other containers start and stop to proceed workflow.
* One or More Member Containers: All containers except for Project Manager, which perform specific task in whole workflow.

## Overall Control Flow in TANGO

Following Sequence Diagram summarize the overall control flow among containers of TANGO.

```mermaid
sequenceDiagram
    participant DC as Docker Compose
    participant PM as Project Manager
    participant LB as Labelling
    participant ANN as AutoNN
    participant CG as Code Gen
    participant GD as General Deployer
    participant OD as OnDevice Deployer
    
    activate DC

    rect rgba(191, 223, 255, 0.7)
        loop TAGO contain image build
           Note right of DC : Build Container Images for TANGO           
        end
    end 

    rect rgba(191, 223, 255, 0.7)
      loop TAGO container creation
        Note right of DC : Start/Run Cotainers for TANGO 
        DC->>PM : Project Manager
        DC->>LB : Labelling
        DC->>ANN : AutoNN   
        DC->>CG : Code Gen
        DC->>GD : General Deplolyer
        DC->>OD : OnDevice Deplolyer      
      end 
    end 

    deactivate DC

    rect rgba(0, 255, 0, 0.4)
      opt Dataset Preparation
         activate LB
         Note right of LB: User defined Dataset labelling
         deactivate LB
      end
    end 

    rect rgba(0, 255, 0, 0.4)
      Note right of PM: Project Setting
      activate PM
      loop
        PM->>PM: Dataset Selection
        PM->>PM: Deploy Target Selection
       end
    end 

    %% ====================
    %% 1. AutoNN
    %% ====================
    Note over PM, ANN: Start AutoNN
    PM->>ANN: start(user_id, prj_id, hb_period=1000)  
    activate ANN
    ANN->>PM: status(status="started", from="autonn")

    loop Every heartbeat period
        ANN->>PM: status(status="running", from="autonn")
    end

    alt AutoNN Fail
        rect rgba(255, 0, 0, 0.3)
          break When AutoNN fails
             ANN->>PM: status(status="fail", from="autonn")
          end
        Note right of PM: Workflow Fails at AutoNN
        end

    else AutoNN Success
        rect rgba(0, 255, 0, 0.3)
          ANN->>PM: status(status="completed", from="autonn")
          deactivate ANN
        end

        %% ====================
        %% 2. Code Gen
        %% ====================
        Note over PM, CG: Start Code Gen
        PM->>CG: start(user_id, prj_id, hb_period=1000)  
        activate CG
        CG->>PM: status(status="started", from="code_gen")

        loop Every heartbeat period
            CG->>PM: status(status="running", from="code_gen")
        end
   
        alt Code Gen Fail
            rect rgba(255, 0, 0, 0.3)
              break When Code Gen fails
                CG->>PM: status(status="fail", from="code_gen")
                Note right of PM: Workflow Fails at Code Gen
              end
            end

        else Code Gen Success
            rect rgba(0, 255, 0, 0.3)
              CG->>PM: status(status="completed", from="code_gen")
              deactivate CG
            end

            %% ====================
            %% 3. Deployment
            %% ====================
            Note over PM, GD: Start Deployment
            PM->>GD: start(user_id, proj_id, hb_period=1000)
            activate GD
            GD->>PM: status(status="started", from="deployment")

            loop Every heartbeat period
                GD->>PM: status(status="running", from="deployment")
            end
            
              alt Deployment Fail
                rect rgba(255, 0, 0, 0.3)
                  break When Deployment Fails
                    GD->>PM: status(status="fail", from="deployment") 
                    Note right of PM: Workflow Fails at Deployment
                   end 
                end
              else Deployment Success
                rect rgba(0, 255, 0, 0.3)
                  GD->>PM: status(status="completed", from="deployment")  
                  deactivate GD
                end
              end              
              Note right of PM: Complete Workflow
        end 
        deactivate PM
    end
    
```
> Sequence Diagram made with [mermaid](https://mermaid-js.github.io/mermaid/#/) by Hongsoog
