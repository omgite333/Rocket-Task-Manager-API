firstly create new project using cargo new todo_app
now in terminal run cargo add serde csv rocket ->these are the crates

 {
1. serde ->
Full form: SERialize + DEserialize
Iska kaam data ko ek format se doosre format me convert karna hai.
Example: Rust struct ko JSON, CSV, TOML, YAML, etc. me convert karna aur wapas laana.

2. CSV crate ->
CSV (Comma-Separated Values) ek file format hai jisme data tables ko store karte hain (Excel jaisa).

3. Rocket ->
Ye ek web framework hai → tumhe easily websites aur APIs banane me help karta hai.

 }

now in terminal run cargo install cargo-watch ->for auto running the code 

---------------------------------------------------------------------------------------------------------------------------

                                          ROCKET FUNDAMENTALS
Ye code ek Rocket web server start karta hai jo root path / par request aane par "Hello Us" return karta hai.

* for static return =>this will give your output on api http://127.0.0.1:8000/
  
use rocket::*;

#[get("/")]
fn hello_user() ->&'static str{
    "Hello Us"
}

#[launch]

fn rocket() ->_{
    rocket::build().mount("/",routes![hello_user])
}

* for dynamic return => this will give your output on http://127.0.0.1:8000/home/name
use rocket::*;

#[get("/home/<name>")]
fn hello_user(name:String) -> String {
    format!("Hello {}",name)
}

#[launch]

fn rocket() ->_{
    rocket::build().mount("/",routes![hello_user])
}
---------------------------------------------------------------------------------------------------------------------------

then add two files task.rs in src and task.csv in crate
in task.csv add all the tasks and the info
in task.rs 