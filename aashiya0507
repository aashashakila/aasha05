import streamlit as st

st.title("Student Marks App")

marks = st.number_input("Enter your marks", 0, 100)

if st.button("Check Result"):
    if marks >= 40:
        st.success("Pass ✅")
    else:
        st.error("Fail ❌")
