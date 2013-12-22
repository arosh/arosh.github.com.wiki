* コンポーネント
* コンテントペイン
* アプレット

## リスナインターフェースとアダプタについて

リスナインターフェースのデフォルト実装がアダプタ(一部のイベントだけ実装したい時)。トレイトが使えたら何の問題もないのに。

レイアウトマネージャ・・・コンポーネントの配置場所を決定

* ボーダーレイアウト -- 東西南北・中央など
* フローレイアウト -- 左から右へ(右端に行ったら次の行)
* グリッドレイアウト(rows, cols)

JPanelでパネルをたくさん作る。コンポーネントにはsetBorder()でボーダーが付けられる

BevelBorder -- 立体的なアレ
EtchedBorder -- 線だけ

ラジオボタンはButtonGroupに追加するとIDか何かが付与される？

```java
import java.awt.*;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.awt.event.MouseAdapter;
import java.awt.event.MouseEvent;

import javax.swing.*;

public class Main extends JApplet {
//	private JButton btn;
	private JLabel label;

	public void init() {
		// コンテナの取得
		Container contentPane = getContentPane();
		
		// ラベルの設定
		label = new JLabel();
		label.setText("こんにちは");
		
		// ボタンの設定
//		btn = new JButton();
		
		// コンテナへの追加
		contentPane.add(label, BorderLayout.NORTH);
//		contentPane.add(btn, BorderLayout.SOUTH);
		
		// イベントリスナーの登録
//		btn.addActionListener(new SampleActionListener());
		
		this.addMouseListener(new MouseAdapter() {
			@Override
			public void mouseClicked(MouseEvent e) {
				label.setText("ご購入ありがとうございます");
			}
			
			@Override
			public void mouseEntered(MouseEvent e) {
				label.setText("いらっしゃいませ");
			}
			
			@Override
			public void mouseExited(MouseEvent e) {
				label.setText("ようこそ。");
			}
		});
	}
	
	/*
	class SampleActionListener implements ActionListener {

		@Override
		public void actionPerformed(ActionEvent e) {
			label.setText("ご購入ありがとうございます");
		}

	}
	*/

}
```

```java
import java.awt.BorderLayout;
import java.awt.Container;
import java.awt.event.KeyAdapter;
import java.awt.event.KeyEvent;

import javax.swing.JApplet;
import javax.swing.JLabel;

public class Main extends JApplet {
	private JLabel lb1;
	private JLabel lb2;

	@Override
	public void init() {
		Container contentPane = getContentPane();

		lb1 = new JLabel("矢印キーで選択して下さい。");
		lb2 = new JLabel();

		contentPane.add(lb1, BorderLayout.NORTH);
		contentPane.add(lb2, BorderLayout.SOUTH);

		addKeyListener(new KeyAdapter() {
			@Override
			public void keyPressed(KeyEvent e) {
				String str;
				int k = e.getKeyCode();

				switch (k) {
				case KeyEvent.VK_UP:
					str = "上";
					break;
				case KeyEvent.VK_DOWN:
					str = "下";
					break;
				case KeyEvent.VK_LEFT:
					str = "左";
					break;
				case KeyEvent.VK_RIGHT:
					str = "右";
					break;
				default:
					str = "他の";
					break;
				}
				
				lb2.setText(String.format("%sキーを押しましたね", str));
			}
		});
	}
}
```

```java
import java.awt.BorderLayout;
import java.awt.Container;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

import javax.swing.JApplet;
import javax.swing.JButton;
import javax.swing.JLabel;

public class Main extends JApplet {
	@Override
	public void init() {
		Container contentPane = getContentPane();
		
		JLabel label = new JLabel("いらっしゃいませ");
		final JButton btn = new JButton("購入");
		
		contentPane.add(label, BorderLayout.NORTH);
		contentPane.add(btn, BorderLayout.SOUTH);
		
		btn.addActionListener(new ActionListener() {
			
			@Override
			public void actionPerformed(ActionEvent e) {
				btn.setText("Thanks!");
			}
		});
	}
}
```

```java
import java.awt.BorderLayout;
import java.awt.Container;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.awt.event.MouseAdapter;
import java.awt.event.MouseEvent;

import javax.swing.JApplet;
import javax.swing.JButton;
import javax.swing.JLabel;

public class Main extends JApplet {
	@Override
	public void init() {
		Container contentPane = getContentPane();
		
		final JButton btn = new JButton("ようこそ。");
		
		contentPane.add(btn, BorderLayout.NORTH);
		
		this.addMouseListener(new MouseAdapter() {
			@Override
			public void mouseEntered(MouseEvent e) {
				btn.setText("いらっしゃいませ。");
			}
			
			@Override
			public void mouseExited(MouseEvent e) {
				btn.setText("ようこそ。");
			}
		});
	}
}
```

```java
import java.awt.BorderLayout;
import java.awt.Container;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.awt.event.KeyAdapter;
import java.awt.event.KeyEvent;

import javax.swing.JApplet;
import javax.swing.JButton;
import javax.swing.JLabel;

public class Main extends JApplet {
	@Override
	public void init() {
		Container contentPane = getContentPane();
		
		JLabel label1 = new JLabel("キーを押してください");
		final JLabel label2= new JLabel("");
		
		contentPane.add(label1, BorderLayout.NORTH);
		contentPane.add(label2, BorderLayout.CENTER);
		
		this.addKeyListener(new KeyAdapter() {
			@Override
			public void keyPressed(KeyEvent e) {
				label2.setText(e.getKeyChar() + "ですね。");
			}
		});
	}
}
```

```java
import java.awt.BorderLayout;
import java.awt.Color;
import java.awt.Container;
import java.awt.FlowLayout;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.awt.event.ItemEvent;
import java.awt.event.ItemListener;
import java.awt.event.MouseAdapter;

import javax.swing.BorderFactory;
import javax.swing.ButtonGroup;
import javax.swing.ImageIcon;
import javax.swing.JApplet;
import javax.swing.JCheckBox;
import javax.swing.JLabel;
import javax.swing.JPanel;
import javax.swing.JRadioButton;
import javax.swing.border.Border;
import javax.swing.border.LineBorder;

/*
 * 途中で打ち切りました
 */

public class Main extends JApplet {

	@Override
	public void init() {
		Container pane = getContentPane();
		
		JLabel label = new JLabel("Hello!");
		
		JRadioButton normal = new JRadioButton("普通");
		JRadioButton bold = new JRadioButton("太字");
		JRadioButton italic = new JRadioButton("イタリック");
		
		ButtonGroup buttonGroup = new ButtonGroup();
		
		buttonGroup.add(normal);
		buttonGroup.add(bold);
		buttonGroup.add(italic);
		
		pane.add(label, BorderLayout.NORTH);
		pane.add(label, BorderLayout.SOUTH);
		
		normal.addActionListener(new RadioButtonAction());
	}
	
	class RadioButtonAction implements ActionListener {

		@Override
		public void actionPerformed(ActionEvent e) {
			
		}
		
	}
}
```

```java
import java.awt.BorderLayout;
import java.awt.Container;

import javax.swing.JApplet;
import javax.swing.JLabel;
import javax.swing.JList;
import javax.swing.JScrollPane;
import javax.swing.event.ListSelectionEvent;
import javax.swing.event.ListSelectionListener;

public class Main extends JApplet {
	@Override
	public void init() {
		Container container = getContentPane();

		final JLabel label = new JLabel();
		
		String str[] = { "鹿目まどか", "暁美ほむら", "美樹さやか", "巴マミ", "佐倉杏子" };
	
		JList list = new JList(str);
		JScrollPane scrollPane = new JScrollPane(list);
		
		container.add(label, BorderLayout.NORTH);
		container.add(scrollPane, BorderLayout.SOUTH);
		
		list.addListSelectionListener(new ListSelectionListener() {
			
			@Override
			public void valueChanged(ListSelectionEvent e) {
				JList li = (JList) e.getSource();
				
				String s = (String)li.getSelectedValue();
				
				label.setText(String.format("%sですね！", s));
			}
		});
	}
}
```