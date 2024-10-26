# 4. Understanding the HASCO/API

### PAREMETERS

* uri - URI of the element affected by the method
* <typeSpecificUri> - 
* elementtype - it is one of the following: 
  * agent  
  * annotation  
  * annotationstem  
  * attribute  
  * codebook    
  * codebookslot  
  * containerslot  
  * da  
  * datafile  
  * dd  
  * deployment  
  * detector  
  * detectorinstance   
  * detectorstem  
  * detectorstemtype  
  * dp2  
  * dsg  
  * entity  
  * ins  
  * instrument 
  * instrumentinstance  
  * instrumenttype  
  * kgr  
  * organization  
  * person  
  * place  
  * platform  
  * platforminstance  
  * possiblevalue  
  * postaladdress  
  * sdd  
  * sddattribute  
  * sddobject  
  * semanticdatadictionary  
  * semanticvariable  
  * slotelement   
  * stream  
  * str  
  * study  
  * studyobjectcollection  
  * studyobject  
  * studyrole  
  * subcontainer  
  * unit  
  * virtualcolumn  

### RETRIEVAL GENERIC


| Type | Method |  
|------|--------|  
| GET  |   /hascoapi/api/uri/:uri |   
| GET  |   /hascoapi/api/urigen/:elementtype |  
| GET  |   /hascoapi/api/usage/:uri |   
| GET  |   /hascoapi/api/derivation/:uri |     
| GET  |   /hascoapi/api/hascotype/:uri     |  
| GET  |   /hascoapi/api/children/:superuri  |  
| GET  |   /hascoapi/api/:elementType/elements/:pageSize/:offset |                                       
| GET  |   /hascoapi/api/:elementType/elements/total                |                                      
| GET  |   /hascoapi/api/:elementType/keywordlanguage/:keyword/:language/:pageSize/:offset |               
| GET  |   /hascoapi/api/:elementType/keywordlanguage/total/:keyword/:language                 |           
| GET  |   /hascoapi/api/:elementType/keyword/:keyword/:pageSize/:offset                   |               
| GET  |   /hascoapi/api/:elementType/keyword/total/:keyword                               |               
| GET  |   /hascoapi/api/:elementType/manageremail/:managerEmail/:pageSize/:offset          |              
| GET  |   /hascoapi/api/:elementType/manageremail/total/:managerEmail                      |              
| GET  |   /hascoapi/api/:elementtype/manageremailbystudy/:studyuri/:manageremail/:pageSize/:offset |      
| GET  |   /hascoapi/api/:elementtype/manageremailbystudy/total/:studyuri/:manageremail        |           
| GET  |   /hascoapi/api/:elementtype/manageremailbysoc/:socuri/:manageremail/:pageSize/:offset    |       
| GET  |   /hascoapi/api/:elementtype/manageremailbysoc/total/:socuri/:manageremail    |                   
| GET  |   /hascoapi/api/:elementtype/manageremailbycontainer/:containeruri/:manageremail/:pageSize/:offset |          
| GET  |   /hascoapi/api/:elementtype/manageremailbycontainer/total/:containeruri/:manageremail  |                     

### RETRIEVAL REVERSE

| Type | Method |  
|------|--------|  
| GET  |    /hascoapi/api/place/contains/place/:uri/:pageSize/:offset |  
| GET  |    /hascoapi/api/place/contains/place/total/:uri  |                                      
| GET  |    /hascoapi/api/place/contains/postaladdress/:placeuri/:pageSize/:offset   |            
| GET  |    /hascoapi/api/place/contains/postaladdress/total/:placeuri         |                  
| GET  |    /hascoapi/api/place/contains/element/:placeuri/:elementtype/:pageSize/:offset   |     
| GET  |    /hascoapi/api/place/contains/element/total/:placeuri/:elementtype  |                  
| GET  |    /hascoapi/api/organization/suborganizations/:uri/:pageSize/:offset    |               
| GET  |    /hascoapi/api/organization/suborganizations/total/:uri   |                            
| GET  |    /hascoapi/api/organization/affiliations/:uri/:pageSize/:offset    |                   
| GET  |    /hascoapi/api/organization/affiliations/total/:uri       |                            
| GET  |    /hascoapi/api/study/dataacquisitions/total/:uri  |                                    
| GET  |    /hascoapi/api/study/studyroles/total/:uri      |                                      
| GET  |    /hascoapi/api/study/socs/:uri/:pageSize/:offset       |                               
| GET  |    /hascoapi/api/study/socs/total/:uri   |                                               
| GET  |    /hascoapi/api/study/virtualcolumns/:uri   |                                           
| GET  |    /hascoapi/api/study/virtualcolumns/total/:uri    |                                    
| GET  |    /hascoapi/api/study/studyobjects/total/:uri  |                                        

### MANAGEMENT GENERIC 

| Type   | Method |  
|--------|--------|  
|  POST  |  /hascoapi/api/:elementType/create/:json   |             
|  GET   |  /hascoapi/api/:elementType/create/:json   |             
|  POST  |  /hascoapi/api/:elementType/delete/:uri  |               
|  GET   |  /hascoapi/api/:elementType/delete/:uri   |              

### RETRIEVAL REPO

| Type | Method |  
|------|--------|  
| GET  |    /hascoapi/api/repo  |         
| GET  |    /hascoapi/api/repo/label/:label  |     
| GET  |    /hascoapi/api/repo/title/:title  |            
| GET  |    /hascoapi/api/repo/description/:description   |   
| GET  |    /hascoapi/api/repo/namespace/default/:abbreviation/:url   |    
| GET  |    /hascoapi/api/repo/namespace/reset  |      
| GET  |    /hascoapi/api/repo/namespace/create/:json  |        
| GET  |    /hascoapi/api/repo/namespace/delete/:abbreviation  |    
| GET  |    /hascoapi/api/repo/namespace/delete  |             
| GET  |    /hascoapi/api/repo/table/informants  |                
| GET  |    /hascoapi/api/repo/table/languages  |                  
| GET  |    /hascoapi/api/repo/table/generationactivities  |        
| GET  |    /hascoapi/api/repo/table/namespaces  |              
| GET  |    /hascoapi/api/repo/table/instrumentpositions  |   
| GET  |    /hascoapi/api/repo/table/subcontainerpositions   |   
| GET  |    /hascoapi/api/repo/ont/load  |                
| GET  |    /hascoapi/api/repo/ont/delete   |                   

### RENDERING/TRANSLATION METHODS

| Type | Method |  
|------|--------|  
| GET  |    /hascoapi/api/instrument/totext/plain/:uri  |       
| GET  |    /hascoapi/api/instrument/totext/html/:uri   |      
| GET  |    /hascoapi/api/instrument/totext/pdf/:uri |           
| GET  |    /hascoapi/api/instrument/tordf/:uri  |      
| GET  |    /hascoapi/api/instrument/tofhir/:uri |              

### CONCEPT-SPECIFIC METHODS

| Type | Method |  
|------|--------|  
| POST |    /hascoapi/api/slots/container/create/:containerUri/:totSlots  |   
| GET  |    /hascoapi/api/slots/container/create/:containerUri/:totSlots  |   
| POST |    /hascoapi/api/subcontainer/update/:json  |                        
| POST |    /hascoapi/api/slots/codebook/create/:codebookUri/:totSlots    |   
| POST |    /hascoapi/api/slots/codebook/delete/:codebookUri   |              
| GET  |    /hascoapi/api/slots/container/attach/:elementUri/:containerSlotUri   |          
| GET  |    /hascoapi/api/slots/container/detach/:containerSlotUri    |                     
| GET  |    /hascoapi/api/slots/codebook/attach/:responseOptionUri/:codebookSlotUri   |     
| GET  |    /hascoapi/api/slots/codebook/detach/:codebookSlotUri    |                               
| GET  |    /hascoapi/api/slotelements/bycontainer/:containerUri   |                        
| GET  |    /hascoapi/api/annotationsbycontainerposition/:containerUri/:positionUri   |     
| GET  |    /hascoapi/api/slots/bycodebook/:codebookUri      |                              
| GET  |    /hascoapi/api/studyobjectcollection/bystudy/:studyUri  |          
| GET  |    /hascoapi/api/virtualcolumn/bystudy/:studyUri   |                 
| GET  |    /hascoapi/api/studyobject/bysoc/:socUri/:pageSize/:offset   |     
| GET  |    /hascoapi/api/studyobject/bysoc/total/:socUri    |                
| GET  |    /hascoapi/api/deployment/:state/:email/:pageSize/:offset   |      
| GET  |    /hascoapi/api/deployment/total/:state/:email   |                  
| GET  |    /hascoapi/api/deploymentbyplatforminstance/:platforminstanceUri/:pageSize/:offset   |  
| GET  |    /hascoapi/api/deploymentbyplatforminstance/total/:platforminstanceUri   |              
| GET  |    /hascoapi/api/stream/:state/:email/:deploymentUri/:pageSize/:offset   |       
| GET  |    /hascoapi/api/stream/total/:state/:email/:deploymentUri    |                  
| GET  |    /hascoapi/api/platforminstance/byplatform/:platformUri/:pageSize/:offset  |   
| GET  |    /hascoapi/api/platforminstance/byplatform/total/:platformUri   |              

### INGESTION METHODS

| Type | Method |  
|------|--------|  
| POST |    /hascoapi/api/ingest/:elementType/:elementUri |   
| GET  |    /hascoapi/api/uningest/:dataFileUri    |          
| GET  |    /hascoapi/api/uningest/mt/:metadataTemplateUri  | 
| GET  |    /hascoapi/api/ingestion/:dataFileUri/log    |      

### TESTING METHODS

| Type | Method |  
|------|--------|  
| GET  |    /hascoapi/test/instrument/create  |                    
| GET  |    /hascoapi/test/instrument/delete |                    
| GET  |    /hascoapi/test/subcontainer/create |                  
| GET  |    /hascoapi/test/subcontainer/delete |                  
| GET  |    /hascoapi/test/detectorstem/create |                  
| GET  |    /hascoapi/test/detectorstem/delete |                  
| GET  |    /hascoapi/test/detector/create   |                    
| GET  |    /hascoapi/test/detector/delete |                      
| GET  |    /hascoapi/test/detector/attach  |                     
| GET  |    /hascoapi/test/detector/detach |                      
| GET  |    /hascoapi/test/containerslot/create |                 
| GET  |    /hascoapi/test/containerslot/delete |                 
| GET  |    /hascoapi/test/codebook/create   |   
| GET  |    /hascoapi/test/codebook/delete   | 
| GET  |    /hascoapi/test/responseoption/create  |               
| GET  |    /hascoapi/test/responseoption/delete |                
| GET  |    /hascoapi/test/responseoption/attach |             
| GET  |    /hascoapi/test/responseoption/detach  | 
| GET  |    /hascoapi/test/codebookslot/create |                  
| GET  |    /hascoapi/test/codebookslot/delete |                  
| GET  |    /hascoapi/test/annotationstem/create  |               
| GET  |    /hascoapi/test/annotationstem/delete  |               
| GET  |    /hascoapi/test/annotation/create   |                  
| GET  |    /hascoapi/test/annotation/delete   |                  
| GET  |    /hascoapi/test/semanticvariable/create  |             
| GET  |    /hascoapi/test/semanticvariable/delete  |             
| GET  |    /hascoapi/test/entity/create  | 
| GET  |    /hascoapi/test/entity/delete  | 
| GET  |    /hascoapi/test/attribute/create  |                    
| GET  |    /hascoapi/test/attribute/delete  |                    
| GET  |    /hascoapi/test/unit/create   |                
| GET  |    /hascoapi/test/unit/delete    |                 

### DOCUMENTATION METHODS

| Type | Method |
|------|--------|
| GET  |    /hascoapi/documentation/elementsmethodlist  |  
| GET  |    /hascoapi/documentation/createinstrumentexample  |  
| GET  |    /hascoapi/documentation/deleteinstrumentexample    |     
| GET  |    /hascoapi/documentation/createdetectorstemexample    |   
| GET  |    /hascoapi/documentation/deletedetectorstemexample   |    
| GET  |    /hascoapi/documentation/createdetectorexample    |       
| GET  |    /hascoapi/documentation/deletedetectorexample   |        
| GET  |    /hascoapi/documentation/retrievalmethodlist  |  
| GET  |    /hascoapi/documentation/queryuriexample    |             
| GET  |    /hascoapi/documentation/queryelementsexample    |        
| GET  |    /hascoapi/documentation/queryelementsexample/keyword   |     
| GET  |    /hascoapi/documentation/queryelementstotalexample/keyword   |     
| GET  |    /hascoapi/documentation/instrumentrenderingexample  |    
| GET  |    /hascoapi/documentation/testingmethodlist  |   
| GET  |    /hascoapi/documentation/repositorymethodlist      | 

### ONTOLOGIES

| Type | Method |
|------|--------|
|  GET |    /hascoapi/ontologies/maintenance |  
                 

[Back](https://github.com/HADatAc/hascorepo-tech-guide/wiki)