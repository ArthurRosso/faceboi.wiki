package org.rosso.sisbov.controller;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.servlet.ModelAndView;
import org.rosso.sisbov.repository.Animais;

@Controller
@RequestMapping("/animais")
public class AnimaisController {

	@Autowired
	private Animais animais;

	public ModelAndView listar() {
		
		ModelAndView modelAndView = new ModelAndView("ListaAnimais");

		modelAndView.addObject("animais", animais.findAll());
		modelAndView.addObject(new Animal());

		return modelAndView;
	}

	public String salvar(Animal animal) {
		this.animais.save(animal);
		return "redirect:/animais";
	}
}