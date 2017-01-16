# Robot scenario
This scenario is very simple to understand our ABC model concept and how simulation works.

![](https://i.imgsafe.org/bf0bc8e379.png)

Above figure is illustration of our case scenario. In scenario, there are three robots. Each robot grab their items and carries items until final lane. 

	public class Movement extends BaseAction {

		public Movement(){
			super.setDuration(1);
			super.setActionType(TYPE.NORMAL);
		}

		@Override
		public void addBenefit(int additionalBenefit) {

		}

		@Override
		public Movement clone() {

			Movement _copy = new Movement();
			_copy.setDuration(1);
			super.setActionType(TYPE.NORMAL);

			return _copy;
		}

		@Override
		public void reset() {

		}

		@Override
		public void randomGenerate() {
			// Not-used
		}

		@Override
		public String getDebugTrace() {
			return null;
		}

		@Override
		public DebugProperty getDebugProperty() {
			return null;
		}
	}

As you can notice from this code, if you don't need to use the abstracted method, then you leave the overridden method as empty. The point is that you need to extend `BaseAction` class.


	public class Robot extends BaseConstituent{

		private int xpos;
		private int ypos;
		private boolean token; // False -> drop, True -> no drop
		private Movement move;
		private Random ranNumGenerator;

		public Robot(int ypos, Movement move){
			this.xpos = 10;
			this.ypos = ypos;
			this.token = false;
			this.move = move;
			this.ranNumGenerator = new Random();
			this.setStatus(Status.IDLE);
		}

		@Override
		public void normalAction(int elapsedTime) {
			if(xpos != 10) {
				int ranNum = this.ranNumGenerator.nextInt(100);
				if (ranNum == 0) {
					token = false; // loose its token;
				}
			}

			if(token) {
				xpos++;
				this.setStatus(Status.IDLE);
			}
			else
				this.setStatus(Status.END);
			if(this.xpos > 20){
				this.updateCostBenefit(0, 0, 1); // SoS-benefit is complete the task
				this.setStatus(Status.END);
			}
		}

		@Override
		public BaseAction immediateAction() {
			if(this.xpos == 10)
			{
				token = true; // token pick
				Movement do_movement = this.move.clone();
				this.setStatus(Status.OPERATING);
				do_movement.startHandle();
				do_movement.addPerformer(this);
				return do_movement;
			}else if(token){
				Movement do_movement = this.move.clone();
				this.setStatus(Status.OPERATING);
				do_movement.startHandle();
				do_movement.addPerformer(this);
				return do_movement;
			}
			return null;
		}

		public BaseAction step(){
			if(this.getRemainBudget() == 0){
				return null; // voidAction, nothing happen
			}else{
				if(this.getStatus() == Status.IDLE){ // Select an action
					BaseAction a = new DummyAction("Immediate action", 0, 0);
					a.addPerformer(this);
					a.setActionType(BaseAction.TYPE.IMMEDIATE);
					return a;
				}else if(this.getStatus() == Status.OPERATING){ // Operation step
					return this.move;
				}
			}
			return null;
		}

		@Override
		public BaseConstituent clone() {
			return null;
		}

		@Override
		public BaseAction getCurrentAction() {
			return move;
		}

		@Override
		public void reset(){
			this.xpos = 10;
			this.token = false;
			super.reset();
		}

		@Override
		public DebugProperty getDebugProperty(){
			return null;
		}

		@Override
		public String getName() {
			return null;
		}
	}

This is the Robot class. You must implement at least three methods; `step`, `immediateAction`, and `normalAction` method. `step` method is generating next action to operate in this CS. 'immediateAction' method is the action takes no time. For example, you can use this method as abstracted decision making mechanism. `normalAction` is the action takes time. Real movement implementation can be implemented here.
