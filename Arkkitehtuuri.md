Backendissä on yhdistetty MVC ja kerrosarkkitehtuuri.

Perinteisestä MVC:stä poiketen service-luokat (kansiossa app/services) ovat käytössä kontrollerien ja modellien välissä kerrosarkkitehtuurin tyyliin. Kaikki kontrollerit kutsuvat service-luokkien metodeja sen sijaan, että käyttäisivät suoraan modelleja. Jokainen service-luokka puolestaan käyttää vain ja ainoastaan oman domainin modellia - muut service-luokat puolestaan kutsuvat toisia service-luokkia.

Service-luokkien ansiosta esimerkiksi muutos tietokannassa aiheuttaa muutostarvetta yleensä lähinnä vain yhdessä service-luokassa, sen sijaan että tarvisi tehdä korjauksia moneen paikkaan.