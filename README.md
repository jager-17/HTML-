package com.flightreservation.service;

import com.flightreservation.model.User;

public interface UserService {

    int saveUser(User user);

    User findByEmail(String email);

    User findById(Long userId);
}
