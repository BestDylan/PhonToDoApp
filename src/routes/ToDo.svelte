<script>

 let todoIteam = $state('');
 let todoList = $state([]);
 let blue = [];
 

    
function additeam(event) {
    event.preventDefault();

    todoList = [...todoList, {
        text: todoIteam,
        done: false
        
    }];
    
    todoIteam= '';
}

//$inspect(todoList);

 function removeItem(event){
    try{

        //turn li -> p on marked done
            if(event.target.value==true){ 
                let oldLi = event.target.parentNode
                //console.log(oldLi);
                let newP = document.createElement('p');
                for (const attr of oldLi.attributes) {
                    newP.setAttribute(attr.name, attr.value);
                }
                newP.append(...oldLi.childNodes);

                oldLi.replaceWith(newP);
            }else{
                //turn p -> li on unmarked
                let oldP = event.target.parentNode
                //console.log(oldP);
                let newLi = document.createElement('li');
                for (const attr of oldP.attributes) {
                    newLi.setAttribute(attr.name, attr.value);
                }
                newLi.append(...oldP.childNodes);

                oldP.replaceWith(newLi);
            }
        } catch {
            error;
            console.log (error);
        }

        localStorage.setItem("funny", event);
     removeMeti(event);
    }
 function removeMeti(Lk){
    //place the "p"s into a diffrent place as well.
    console.log(Lk);

    let sWervf=Document.querySelector(".enod");

    let grab=Document.querySelector(".done");

    localStorage.setItem("lastDone", sWervf);

    try{
    for (i; grab.item = i; i--){
        ///=| was supossed to be includes; to search/see if the (in this case) the innerHTML contained "<p>" instead of being exsactly that...
        if(grab.innerHTML == "<p>"){
            //The rest of the funtion would do what it's supossed to if their was an "includes" opperation like the one I discribed needing and meaning to use in the last comment.
            blue += grab.innerHTML;
        } else {
            try{
                blue -= grab.innerHTML;
            }catch {
                error;
                console.log (error);
            }
        }
        sWervf=blue;
    }
    localStorage.setItem("doneItems", blue);
    } catch {
         error;
         console.log (error);
        }

 }
</script>



<form onsubmit={additeam}>
    <input type ="text" name="todo-iteam" id="todo-iteam" bind:value={todoIteam}>
    <button type = 'submit'> Add To List </button>
</form>

<div class = "ww3">
    <ol>
        {#each todoList as item, index}
            <li class = "em" >
                <span class:done={item.done}>{item.text}</span>
                <input type="checkbox" bind:checked={item.done} onclick={()=> removeItem(event)}>
            </li>

            <li class = "me" >
                <span class:enod={item.done}>{item.text}</span>
            </li>
        {/each}
    </ol>
</div>

<style> .em {
    padding: 0.5vw;
}

.done {
    color: gray;
    text-decoration: line-through;
}
</style>