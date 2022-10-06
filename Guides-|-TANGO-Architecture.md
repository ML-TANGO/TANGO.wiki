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

Following Sequence Diagram summarize the overall control flow among containers within TANGO.

```mermaid
sequenceDiagram
    participant DC as Docker Compose
    participant PM as Project Manager
    participant LB as Labelling
    participant ANN as AutoNN
    participant Vis2Code as Visulaizer
    participant CG as Code Gen
    participant CD as Cloud Deploy
    participant OD as OnDevice Deploy
    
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
        DC->>ANN : Vis2Code        
        DC->>CG : Code Gen
        DC->>CD : Cloud Deploly
        DC->>OD : OnDevice Deploly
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
    PM->>ANN: start(user_id=uid, prj_id=pid) 
    ANN-->>PM: HTTP response with "starting"
    activate ANN

    loop Every heartbeat period in Project Manager
        PM->>ANN: status_request(user_id=uid, project_id=pid)
        ANN-->>PM: HTTP response 200 OK with text/plain "running"
    end

    alt AutoNN Fail
        rect rgba(255, 0, 0, 0.3)
          break When AutoNN fails
             ANN->>PM:status_report(conatiner_id="autonn", user_id=uid, project_id=pid, result="falied")
          end
        Note right of PM: Workflow Fails at AutoNN
        end

    else AutoNN Success
        rect rgba(0, 255, 0, 0.3)
          ANN->>PM:status_report(conatiner_id="autonn", user_id=uid, project_id=pid, result="success")
          deactivate ANN
        end
 
        Note over PM, Vis2Code: Optionally, User can modify the AutoNN's output NN model with Visualizer.

        %% ====================
        %% 2. Code Gen
        %% ====================
        Note over PM, CG: Start Code Gen
        PM->>CG: start(user_id, prj_id)  
        CG-->>PM: HTTP response with "starting"
        activate CG

        loop Every heartbeat period in Project Manager
            PM->>CG: status_request(user_id=uid, project_id=pid)
            CG-->>PM: HTTP response 200 OK with text/plain "running"
        end
   
        alt Code Gen Fail
            rect rgba(255, 0, 0, 0.3)
              break When Code Gen fails
                CG->>PM:status_report(conatiner_id="code_gen", user_id=uid, project_id=pid, result="falied")
                Note right of PM: Workflow Fails at Code Gen
              end
            end

        else Code Gen Success
            rect rgba(0, 255, 0, 0.3)
              CG->>PM:status_report(conatiner_id="code_gen", user_id=uid, project_id=pid, result="success")
              deactivate CG
            end

            %% ====================
            %% 3. Deployment
            %% ====================
            alt Cloud Deployment 
                %% ====================
                %% 3.1 Cloud Deployment
                %% ====================
                Note over PM, CD: Start Cloud Deployment
                PM->>CD: start(user_id, prj_id)  
                CD-->>PM: HTTP response with "starting"
                activate CD

                loop Every heartbeat period in Project Manager
                    PM->>CD: status_request(user_id=uid, project_id=pid)
                    CD-->>PM: HTTP response 200 OK with text/plain "running"
                end  %% end of loop
            
                alt Cloud Deployment Fail
                    rect rgba(255, 0, 0, 0.3)
                        break When Cloud Deployment Fails
                            CD->>PM:status_report(conatiner_id="cloud_deployment", user_id=uid, project_id=pid, result="falied")
                            Note right of PM: Workflow Fails at Cloud Deployment
                        end %% end of break
                    end %% end of rect

                else Cloud Deployment Success
                    rect rgba(0, 255, 0, 0.3)
                        CD->>PM:status_report(conatiner_id="cloud_deployment", user_id=uid, project_id=pid, result="success")
                        deactivate CD
                    end %% end of rect
                end %% end of alt else   \
                Note right of PM: Complete Workflow         
                
            else OnDevice Deployment
                %% ====================
                %% 3.2 OnDevice Deployment
                %% ====================
                Note over PM, OD: Start OnDevice Deployment
                PM->>OD: start(user_id, prj_id)  
                OD-->>PM: HTTP response with "starting"
                activate OD

                loop Every heartbeat period in Project Manager
                    PM->>OD: status_request(user_id=uid, project_id=pid)
                    OD-->>PM: HTTP response 200 OK with text/plain "running"
                end  %% end of loop
            
                alt OnDevice Deployment Fail
                    rect rgba(255, 0, 0, 0.3)
                        break When Cloud Deployment Fails
                            OD->>PM:status_report(conatiner_id="ondevice_deployment", user_id=uid, project_id=pid, result="falied")
                            Note right of PM: Workflow Fails at OnDevice Deployment
                        end %% end of break
                    end %% end of rect
                    
                else OnDevice Deployment Success
                    rect rgba(0, 255, 0, 0.3)
                        OD->>PM:status_report(conatiner_id="ondevice_deployment", user_id=uid, project_id=pid, result="success")
                        deactivate OD
                    end %% end of rect

                    Note right of PM: Complete Workflow
                    deactivate PM

                end %% end of alt else for OnDvice Deployment Fail/Success             

            end %% end of alt else for Cloude/OnDvice Deployment
        end %% end of alt else for Code Gen Fail/Success
    end
```
> Sequence Diagram made with [mermaid](https://mermaid-js.github.io/mermaid/#/)
