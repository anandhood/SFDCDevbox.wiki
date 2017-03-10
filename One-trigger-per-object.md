````javascript
trigger <TriggerName> on <ObjectName> (before insert,before update,before delete,
										after insert,after update,after delete){

    
}

public class TriggerHandler{
	
	public void handleTrigger(	trigger.new newList, 
								trigger.newMap newMap, 
								trigger.old oldList, 
								trigger.oldMap oldMap){
		//Before 								
			if(trigger.isBefore && trigger.isInsert){
				// Your helper class method
				// Your helper class method
				// Your helper class method
			}

			if(trigger.isBefore && trigger.isUpdate){
				// Your helper class method
				// Your helper class method
				// Your helper class method
			}

			if(trigger.isBefore && trigger.isDelete){
				// Your helper class method
				// Your helper class method
				// Your helper class method
			}

		//After 								
			if(trigger.isAfter && trigger.isInsert){
				// Your helper class method
				// Your helper class method
				// Your helper class method
			}

			if(trigger.isAfter && trigger.isUpdate){
				// Your helper class method
				// Your helper class method
				// Your helper class method
			}

			if(trigger.isAfter && trigger.isDelete){
				// Your helper class method
				// Your helper class method
				// Your helper class method
			}

	}
}
````

