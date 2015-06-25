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

当然，你喜欢的话，可以这么玩，虽然很蠢就是了（噗）

    $.add(Object actor1).add(Object actor2).add(Object actor3,Object actor4,Object actor5).add(actor....);

你可以放入无数个actor参数，等等，你发现了什么？为什么传入的参数类型是“Object”类型而不是“Actor”类型？

是的，恭喜你发现这个问题，query对象不仅支持传入Actor类型的参数，还支持其他的参数，您可以传入：

* Actor对象
* Cell对象：cell是table组件里的东西，您可以直接把cell传入到query里，query会读取cell里的那个actor元素。
* ButtonGroup对象：这个buttonGroup对象的比较少，作用是存放一组的按钮，不过query同样支持这个对象，query会把里面的所有按钮都存入自身里。
* Stage对象：没错，您还可以用$.add(stage)这种玩法，query将会把stage里的所有actor都存入自身。
* GdxQuery对象：您还可以存入另一个query对象，query将会把另一个query内的元素取出并且存入自身。

所以您现在可以这么装逼了：

    $.add($.add($.add($.add(new Actor()))));

虽然这段代码并除了恶心人以外没有任何卵用，哈哈。