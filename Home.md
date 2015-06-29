`               // 开始创建游戏
		System.out.println(FunnyUtil.getGameInfo());
		int player = 7;
		// 如果是重新开始游戏，则需调用FunnyUtil.getHomeid()获取房间号
		final String homeid = FunnyUtil.getHomeid();
		// 如果已经在游戏中，则重复输入之前已经获取到的房间号无需重新生成
		FunnyUtil.createPlayMain(homeid, player);
		// 用户创建游戏后的信息反馈
		System.out.println(FunnyUtil.printGameStartInfo(homeid, player));
		
		// 游戏创建后玩家加入房间参与游戏
		System.out.println("##############################################");
		// 模拟玩家输入房间号开始游戏的场景
		for (int i = 0; i < player; i++) {
			
			new Thread(){public void run() {
				System.out.println(FunnyUtil.enjoyGame(homeid));
				System.out.println("==============================================");
			    }}.start();
			
		}
		// 模拟游戏时间
		Thread.sleep(5000);
		// 游戏结束
		
		// 相同的房间号开启游戏
		System.out.println("游戏再一次开始了！");
		// 房间号知道了，只需输入房间号
		int againPlayerCount = FunnyUtil.getPayerCount(homeid);
		FunnyUtil.createPlayMain(homeid, againPlayerCount);
		// 用户创建游戏后的信息反馈
		System.out.println(FunnyUtil.printGameStartInfo(homeid, againPlayerCount));
		
		// 游戏创建后玩家加入房间参与游戏
		System.out.println("##############################################");
		// 模拟玩家输入房间号开始游戏的场景
		for (int i = 0; i < againPlayerCount; i++) {
			
			new Thread(){public void run() {
				System.out.println(FunnyUtil.enjoyGame(homeid));
				System.out.println("==============================================");
			    }}.start();
			
		}`