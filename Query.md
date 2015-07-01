#Query#

query是GDX-Query的核心组件之一。

我也懒得写wiki，所以长话短说。

#基本用法#

首先，query组件（GDXQuery.class这个文件），我们会发现里面有非常非常多的方法，看起来很复杂，其实呢，仔细看每个方法的名字，你会发现有种熟悉的酸爽，是的，这些方法和actor里面的基本完全一样。

我们正常调用一个actor是：

    Actor actor=new Actor();
    actor.setPosition(100,200);
    actor.setColor(1,1,1,0);
    ...

好，我们如何让一个普通的actor对象变为query对象呢？

只需要这么做:

    GDXQuery query = $.add(actor);

可以看出来，我们一切的起始都是这个叫$.add的方法，我们往里面传入actor即可，返回的就是一个query对象。

接下来我们就像正常的调用actor一样，调用这个query对象。

    query.setPosition(100,200);
    query.setColor(1,1,1,0);

好，基本的语法就是这样的，query里除了几个特殊的方法外，其他的方法名字都和调用一个actor一样，基本没有任何学习成本，开箱即用~

那么，query相比actor的优势是什么呢？

我们可以使用“链式编程”（不懂可以百度，说白了就是调用一个方法后，返回自身，然后可以继续调用），不废话，直接上代码。

    GDXQuery query = $.add(new Actor()).setPosition(100,200).setColor(1,1,1,0);

怎么样，用一句话就完成了上面那好几行的代码，链式编程的优势在于精简、代码可读性强，并且甚至可以不需要创建变量。


#如何把query对象放到stage里#

好，现在您可能已经简单的摸索过query了，那么我们光调用各种方法是没有任何卵用的，我们需要把它放到stage里。<br/>
query提供了两种方法来和stage联动，分别是：

    query.appendTo(stage);

调用appendTo方法，需要一个stage参数，调用后，query内部的所有actor元素都会存入stage里，

另一种方法就是“被动”式了：

    stage.addActor(query.getItem());

可以发现，我们使用了一个叫getItem的方法，他的作用就是，取出query对象的第一个元素（为什么叫第一个，因为一个query对象不仅仅可以存入一个actor，还可以同时控制多个actor）。

当然，如果你的query对象里有多个actor，getItem显然是不好的，我们需要手动的遍历query内元素然后存入stage里：

    for(Actor actor:query.getItems())
        stage.addActor(actor);

显然这需要两行代码来完成，不符合我们query的简洁性，所以我推荐您还是使用query.appendTo方法来完成。

当然当然，appendTo并不是只能存入stage，appendTo可以传入三种参数：
* Stage对象：当参数是stage对象时，query会把自身的所有actor元素都依次存入stage里。
* Group对象：group也是scene2d.ui的一个组件，作用是存放一组actor元素，当检测为group对象时，和stage相同，会存入自身所有元素至group里。
* Table对象：当检测到的是table对象时，query会把自身所有元素存入table里，**每存入一个元素都会row()一次哦。**

#高级装逼玩法#
上面的就是基本的query方法了，掌握了这些，就足以让您的UI代码立刻精简，但这些还远远不够，我们还需要来点花式装逼。

### 多个actor？ ###

query对象并不是只能处理一个actor，他可以同时处理多个actor，您可以把一堆actor放到一个query对象里，当比如调用setPosition这样的方法时候，将会把内部所有的actor都setPosition到您指定的位置！

如何存入多个actor？同样的我们使用下面的方法

    $.add(Object obj1,Object obj2,Object obj3...);

或者我们可以在原有的query对象基础上追加新的元素：

    query.add(Object obj1,Object obj2,Object obj3...);

同时，query内还有一个叫and()的方法，它和add()方法是完全一样的，只不过方法名字不同，这个仅仅是给那些语义强迫症患者提供的。

当然，你喜欢的话，可以这么玩，虽然很蠢就是了（噗）

    $.add(Object actor1).and(Object actor2).add(Object actor3,Object actor4,Object actor5).add(actor....);

你可以放入无数个actor参数，等等，你发现了什么？为什么传入的参数类型是“Object”类型而不是“Actor”类型？

是的，恭喜你发现这个问题，query对象不仅支持传入Actor类型的参数，还支持其他的参数，您可以传入：

* Actor对象
* Cell对象：cell是table组件里的东西，您可以直接把cell传入到query里，query会读取cell里的那个actor元素。
* ButtonGroup对象：这个buttonGroup对象用的比较少，作用是存放一组的按钮，不过query同样支持这个对象，query会把里面的所有按钮都存入自身里。
* Stage对象：没错，您还可以用$.add(stage)这种玩法，query将会把stage里的所有actor都存入自身。
* GdxQuery对象：您还可以把另一个query对象作为参数，query将会把另一个query内的元素取出并且存入自身。
* Collection对象：最后，您也可以把一个collection对象（如ArrayList、LinkedList）当成参数，query会遍历collection内的元素然后存入。

所以您现在可以这么装逼了：

    $.add($.add($.and($.add(new Actor()))));

虽然这段代码并除了恶心人以外没有任何卵用，哈哈。

### onClick ###

GDX-Query为你提供了一个简单的方法来创建click（单击）的响应：

    query.onClick(Runnable runnable);
    query.click();

顾名思义，这个方法是创建一个单击事件，你可以传入一个runnable，当query内的元素被单击的话，会执行这个回调。同时你也可以手动调用这个回调（query.click())。

### first, last, next, prev, father ###

这个属于query里比较有意思的几个方法，我先举个栗子：

    $.add($.image("badlogic.jpg"),$.image("badlogic.jpg")).first().setColor(Color.RED).setPosition(50, 50).next().setColor(Color.GREEN).setPosition(200, 200).getFather().appendTo(stage);

怎么样，是不是代码有点长的过分？我们慢慢解读上面这坨代码

首先，我们先是add了两个image：

    $.add($.image("badlogic.jpg"),$.image("badlogic.jpg"))

这时候，我们是一个拥有两个image元素的query对象，接下来我们调用了一个神奇的方法：

    (...query).first();

什么是first？顾名思义嘛，first就是取出当前query对象里第一个actor元素，返回的是一个query对象。

接着我们仍然是对这个first()的query对象进行一些普通操作：

    (...query).setColor(Color.RED).setPosition(50,50);

最神奇的地方来了，我们紧接着又执行了一个奇怪的方法：

    (...query).next();

顾名思义，next方法就是取出下一个元素，可是，我们发现，刚才调用了first()方法，导致返回的那个query对象里面已经不是两个image元素了，而是只有一个image元素的query对象，那么调用next()是如何取出第二个元素的呢？

这就涉及到了“父对象”的概念，我本来想叫parent来着，后来发现libgdx的actor本来就有个叫getParent方法（也是得到父类actor的方法），那好吧，我们干脆痛快的叫他爸爸（father）好了，哈哈。

我们当调用first()、last()、next()、prev()这几个方法的时候，将会返回的是一个新的“子对象”query，这个query元素里会有一个actor对象，他就是父query里的某个元素，同时这个子元素query有些小特殊，他会记录自己的父元素，所以即便你在子元素里调用前面的四个方法，同样的也会继续操作父元素而不是子元素。

同样，我们可以手动的调用getFather()来获取父元素（如果没有父元素，将返回一个空的（是空的，不是null）的query对象）。

### find,not,equals,equalClassType,rollBack ###
query对象提供了一个简陋的find方法（当然不可能有jquery那么强大）：

    query.find(Button.class,actor2);

你可以传入一个或多个Class类型的参数，或者直接传入一个或多个actor，query将会遍历出所有符合这个Class类型的元素或直接比较actor，然后返回一个新的query元素。

我们来做一个find的小案例：

需求：我们有一个stage，里面存了一堆元素，现在，我们的需求是，当单击这个stage里的所有ImageButton和Label对象，就会播放一个音效声。

正常的写法：

    for(Actor actor:stage.getActors()){
        if(actor instanceof ImageButton || actor instanceof Label){
            actor.addListener(new InputListener(){
                public boolean touchDown (InputEvent event, float x, float y, int pointer, int button) {
                    Music.play("xxx");
                    return true;
                }
            });
        }
    }

使用gdx-query的写法：

    $.add(stage).children().find(ImageButton.class,Label.class).onClick(new Runnable(){
        public void run(){
             Music.play("xxx");
        }
    });

同样，query提供了一个not方法，你可以传入一个或者多个object参数（object将会根据不同类型，最终都被解析为actor，和$.add一致），将返回一个新的query，他会剔除你在not里加的那些object(s)。

    Actor actor1 = new Actor();
    Actor actor2 = new Actor();
    GDXQuery query = $.add(actor1,actor2);
    (query == [actor1,actor2])
    
    query.not(actor1);
    (query == [actor2])

query重写了equals对象，他会判定query内**第一个**元素和比较的元素是否一致。
不过，query也提供了一个叫equalClassType的方法，他和equals的区别是，前者比较对象的类型（class），后者比较对象。

最后，和getFather类似，当你使用find和not方法后，得到的结果集是过滤后的，那么，如果你希望返回上一次的搜索操作（也就是撤销find和not），你可以直接使用：

    $.add(actor1,actor2)
    (query == [actor1,actor2])
    (...).find(Actor.class)
    (query == [actor1,actor2])
    (...).find(actor1)
    (query == [actor1])
    (...).setPosition(100,200).setWidth(300)
    (query == [actor1])
    (...).rollBack()
    (query == [actor1,actor2])

怎么样，简单易懂吧。
### children ###
query的children方法可以获取当前actor内部所有的子actor，在libgdx，可以容纳子元素的actor组件有group，list，selectbox以及table，children元素都会依次把他们取出，然后返回一个新的query对象。

### 空的query对象 ###
query对象默认的情况下，永远不会返回一个null值，来来来少废话多看代码：

    $.add().setColor(Color.RED).getItem();

我们可以看到，我们调用了$.add()方法来创建一个query元素，然而，我们并没有在这个方法里传入任何的actor！这也就导致返回的query里不会有任何的actor元素，我们可以调用isEmpty或者length方法来试试：

    System.out.println($.add().length());
    System.out.println($.add().isEmpty());

正常情况下，控制台将会输出：

    0
    true

没错，因为我们没有传入actor元素，所以query肯定是空的，输出的也是0和true。

但为什么我们仍然可以setColor甚至是getItem？

其实这里我最开始设计的时候，打算当你调用一个空的query的任何方法时候，都会throw 一个错误，但是想了想，这样其实并没有什么卵用，反而会写起来很麻烦（噗这个才是重点），于是我设计成了当你在空的query对象时却要调用getItem时，将返回一个新的Actor元素（他就是一个完完全全被new出来的actor，什么都没有的东西）。

同时，你在空query的情况下，调用其他的方法，比如setColor、setSize之类的，都不会被query执行。

当然，你如果对一个空的query对象调用一些get类型的方法，比如getColor，getX，getY之类的，返回的都是一个new Actor().getColor()、new Actor().getX()，虽然不会报错，但返回的数据肯定也是毫无意义的哦。

### 年度最佳装逼大法 ###

query提供了一个方法：

    query.run(QueryRunnable run);

在这个run方法里，你可以执行一系列的事情，而QueryRunanble是一个和runnable类似的回调，不同的是，他会提供你一个query参数，这个query参数就是当前query自身。

来一个装逼用的：

    $.add(new Actor()).setPosition(100,200).setColor(1,1,0,1).run((self)->{
        self.setColor(0,1,1,0);
    }).appendTo(stage);

至于这个run方法到底有什么卵用嘛……这个看个人摸索咯